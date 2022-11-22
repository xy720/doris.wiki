# 写入流程

```
BetaRowsetWriter
      |
      v
SegmentWriter
      |
      v
ColumnWriter
      |
      v
PageBuilder、IndexBuilder、NullBitmapBuilder
```



## 写入分为三个阶段

### 一、init阶段

```
BetaRowsetWriter::init()        初始化segment_writer
         |
         v
SegmentWriter::init()           根据tablet_schema创建ColumnWriter的类型并init
         |                      一般类型   --->   ScalaColumnWriter
         |                      Array类型  --->   ArrayColumnWriter
         |                                               |--------------_item_writer(ColumnWriter)
         |                                               |--------------_offset_writer(ScalaColumnWriter)(BigInt/UInt64_t)
         |                                               |--------------_null_writer(ScalaColumnWriter)(TinyInt)
         v
ColumnWriter::init()            ScalaColumnWriter::init()
                                        |----------------创建_null_bitmap_builder
                                        |----------------创建_page_builder
                                                                |---------数字类型   bitshuffle/plain编码,默认bitshuffle
                                                                |---------字符串类型  dict编码
                                                                |---------Array类型  bitshuffle编码？(感觉没有意义)
                               ArrayColumnWriter::init()
                                        |---------------_offset_writer::init()
                                        |---------------_null_writer::init()
                                        |---------------_item_writer::init()

```

### 二、写入阶段

```
BetaRowSetWriter::add_block()
        |
        v
SegmentWriter::append_block()   向量化引擎对对内存block内每个Column的数据进行了一次转化，转化成了存储层对应的格式
        |                              |-----------------    一般类型  ---> 不做任何转化
        |                              |-----------------    Array类型 ---> 将ColumnArray转化为PaddedPodArray<CollectionValue>,
        |                                                                  需重新分配一段地址存放PaddedPodArray<CollectionValue>,没有发生拷贝
        v
ColumnWriter::append()          插入一批次数据
                                       |-----------------    列可为空  ---> append_nullable   if null_map is [1, 1, 1, 0, 0], step is 3 and 2
                                                                                  |---------- is null     --->  append_nulls(step)
                                                                                  |---------- is not null --->  append_data(uint8* data, step)

                                                                                  ScalaColumnWriter::append_nulls(step) 写入 _null_bitmap_builder
                                                                                  ScalaColumnWriter::append_data(uint8* data, step) 写入 _page_builder 
                                                                                                                                    再写入 _null_bitmap_builder

                                                                                  ArrayColumnWriter::append_nulls(step) 
                                                                                           |----------  _offset_writer::append_data()
                                                                                           |----------  _null_writer::append_data()
                                                                                  ArrayColumnWriter::append_data(uint8* data, step)
                                                                                           |----------  _offset_writer::append_data() 
                                                                                           |----------  _item_writer::append_data()
                                                                                           |----------  _null_writer::append_data()
```

#### PageBuilder:

以bitshuffle为例，存放了两段连续的地址_data和_buffer，用faststring包装

* _data   --- 存放append进来的数据
* _buffer --- 存放压缩后的数据

各类型对应的ecoding方式;

```
TINYINT/SMALLINT/INT/BIGINT/LARGEINT	BIT_SHUFFLE
FLOAT/DOUBLE/DECIMAL	                BIT_SHUFFLE
CHAR/VARCHAR	                        DICT
BOOL	                                RLE
DATE/DATETIME	                        BIT_SHUFFLE
HLL/OBJECT	                        PLAIN
ARRAY                                   BIT_SHUFFLE
```

当前page_builder内的地址写满后, column_writer调用finish_current_page()方法生成一个压缩后的DataPage,多次flush生成一个DataPage链表

```
|---------------------|         |---------------------|         |---------------------|
| Data Page 0         |         | Data Page 1         |         | Data Page 2         |
|                     |         |                     |         |                     |
| vector<Slice> data  | ------> | vector<Slice> data  | ------> | vector<Slice> data  | ------> ...
| PageFooterPB footer |         | PageFooterPB footer |         | PageFooterPB footer |
| Page* next          |         | Page* next          |         | Page* next          |
|---------------------|         |---------------------|         |---------------------|
```

一个DataPage的存储结构

```
-----------------------------------------
|                                       |
|                Data                   |
|                                       |
|---------------------------------------|
|              Null Bitmap              |           Struct Page {
|---------------------------------------|                  std::vector<OwnedSlice> data;
|          |   Type(Data_Page)          |                  PageFooterPB footer;
|  Page    |----------------------------|                  Page* next = nullptr;
|          |   UncompressedSize         |           }
| Footer   |----------------------------|
|          |   FirstOrdinal             |
|          |----------------------------|
|          |   NumValues                |
|          |----------------------------|
|          |   NullMapSize              |
|---------------------------------------|
```

一个Segment的存储结构

```
-----------------------------------------
|          |            | Data Page 0   |
|          |  Column    |---------------|
| Data     |    a       |     ...       |
| Region   |            |---------------|
|          |            | Data Page N   |
|          |------------|---------------|
|          |  Column    | Data Page 0   |
|          |    b       |---------------|
|          |            |     ...       |
|          |------------|---------------|
|          |            ...             |
|          |----------------------------|
|          |  Column    | Data Page 0   |
|          |    n       |---------------|
|          |            |     ...       |
|----------|------------|---------------|
| Index    |            | Bloom Filter  |
| Region   |  Column    |---------------|
|          |    a       | Bitmap Page   |
|          |  Index     |---------------|
|          |            | Ordinal Index |
|          |------------|---------------|
|          |           ...              |
|          |----------------------------|
|          |    short key index         |
|----------|----------------------------|
|          |       File Footer          |
|          |----------------------------|
| Footer   |  CheckSum  |  length       |
|          |----------------------------|
|          |       Magic Code           |
|----------|----------------------------|
```

假设一个表为:

```
+-------+----------------+------+-------+---------+-------+
| Field | Type           | Null | Key   | Default | Extra |
+-------+----------------+------+-------+---------+-------+
| k1    | INT            | Yes  | true  | NULL    |       |
| k2    | ARRAY<INT(11)> | Yes  | false | NULL    | NONE  |
+-------+----------------+------+-------+---------+-------+
```

那么它的segment的data region应该是:

```
-----------------------------------------
|          |            | Data Page 0   |
|          |  Column    |---------------|
| Data     |    k1      |     ...       |
| Region   |            |---------------|
|          |            | Data Page N   |
|          |------------|---------------|
|          |  Column    | Data Page 0   |
|          |  offset    |---------------|
|          |            |     ...       |
|          |------------|---------------|
|          |  Column    | Data Page 0   |
|          |  null_map  |---------------|
|          |            |     ...       |
|          |------------|---------------|
|          |  Column    | Data Page 0   |
|          |  item      |---------------|
|          |            |     ...       |
|----------|------------|---------------|
```

### 三、落盘阶段

```
BetaRowSetWriter::flush()
      |
      v
SegmentWriter::finalize()
      |
      v
ColumnWriter::write_data()    对DataPage链表的每个压缩后的page进行落盘
                                            |--------------- ScalaColumnWriter::write_data() 调用PageIO方法进行落盘
                                            |--------------- ArrayColumnWriter::write_data()
                                                                       |------------ _offset_writer::write_data()
                                                                       |------------ _null_writer::write_data()
                                                                       |------------ _item_writer::write_data()
```