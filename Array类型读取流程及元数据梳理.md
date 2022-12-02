问题：
1、怎么避免读取struct的全部列
2、怎么设计struct的ordinal index


读取流程
一、init

1、prepare阶段
Scanner::prepare()        根据fe发送的tuple和slot来初始化返回列 (DescriptorTbl)

2、open阶段
Scanner::open()                 
      |
      v
BlockReader::init()       传入返回列，只读取特定的列,初始化读取模式为duplicate_key
      |
      v
CollectorIterator::init()
      |
      v
BetaRowsetReader::init()   根据版本号从缓存中取出segment对象
      |                                             Segment
      |                                                |--------vector<ColumnReader>(存放所有列的全集)
      |                                                |--------footer
      v
SegmentIterator::init()    根据传入的列来创建column_iterator   segment->new_iterator()
      |
      v
ColumnIterator::init()     FileColumnIterator::init()
                           ArrayColumnIterator::init()
                                    |--------------------_offset_iterator::init()
                                    |--------------------_item_iterator::init()
                                    |--------------------_null_iterator::init()

二、读取阶段
Scanner::next_block_with_aggregation()
      |
      v
BlockReader::_direct_next_block() block
      |
      v
BetaRowSetReader::next_block()    rowset_block
      |
      v
SegmentIterator::next_batch()
      |
      v
ColumnIterator::next_batch()       FileColumnIterator::next_batch()
                                   ArrayColumnIterator::next_batch()
                                           |------------------------_offset_iterator::next_batch()
                                           |------------------------_item_iterator::next_batch()
                                           |------------------------_null_iterator::next_batch()

                                   StructIterator  -->   ColumnStruct --  Columns -------  ColumnNullable  +field
                                           |------------------------_a_iterator      |---  Column
                                           |------------------------_b_iterator
                                           |------------------------_c_iterator

                                   Array<Nullable(Int)>
                                           |----offset    -be create
                                           |----item
                                           |----null
                                   Struct<field a:Int, field b:Int, field c:Int>
                                           |----a         -fe create
                                           |----b
                                           |----c
Select s.x from table

一个STRUCT <a: INT, b: INT, ... n INT>类型列s的存储结构

Table {a, b, c}
-----------------------------------------
|          |            | Data Page 0   |
|          |  Column    |---------------|
| Data     |  s.a       |     ...       |
| Region   |            |---------------|
|          |            | Data Page N   |
|          |------------|---------------|
|          |  Column    | Data Page 0   |
|          |  s.b       |---------------|
|          |            |     ...       |
|          |------------|---------------|
|          |            ...             |
|          |----------------------------|
|          |  Column    | Data Page 0   |
|          |  s.n       |---------------|
|          |            |     ...       |
|----------|------------|---------------|
| Index    |            | Bloom Filter  |
| Region   |  Column    |---------------|
|          |  s.a       | Bitmap Page   |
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

存储结构和元数据

Tablet          TabletMeta          (建表时生成)         通过fe发送过来的TCreateTabletReq生成
  |                 |
  v                 v
Rowset          RowsetMeta          (导入时生成)
  |                 |
  v                 v
Segment         SegmentFooter       (导入时生成)
  |                 |
  v                 v
Column          ColumnMeta          (导入时生成)


协议部分

写入:
TCreateTabletReq (CreateTable/SchemaChange发送)
      |
      v
TTabletSchema    (通过fe元数据生成)
      |
      v
   TColumn       (通过fe元数据生成)

读取
DescriptorTbl
      |
      v
TupleDescriptor
      |
      v
SlotDescriptor   (可确定返回列)


To do
元数据：
一、协议层支持子列 (已支持)
二、fe元数据支持子列,slot,tuple,column等等 (未支持)
三、支持建表语句去创建tablet_schema (未支持)
四、tablet_schema支持struct field (未支持)

1、构造函数
2、s.x
3、from_json/to_json

写入：
一、支持嵌套的StructWriter (未支持)
二、支持向量化格式转存储层格式 (未支持)

读取
一、支持嵌套的StructIterator (未支持)

计算
一、支持ColumnStruct、DataTypeStruct、Struct Field (未支持)





