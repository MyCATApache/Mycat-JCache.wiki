内存池部分代码在 Slabs.java类里

初始化
=====

1. jcache启动时,会预分配一整块内存给内存池.如果操作系统支持大内存页.建议开启
2. 分配一个大小是64的slabclass数组.并根据增长因子factor（默认为1.25）,初始化每个slabclass 的chunk 的大小,及对应的slab内可以容纳的chunk 的数量. 同一个slabclass 内, 所有的chunk大小相同.<br>
   计算公式为:（1024*1024）/chunksize.<br>
   一个slab 的大小固定为1M，一个chunksize 的最大大小也为1M.<br>
   因为slab 和chunk最大值固定为1M,随着chunksize 的逐渐增加,slab内分配的chunk数量逐渐减少.当chunksize大于1M时,不再初始化新的slabclass.
3. 初始化每个slabcalss 时,会预先分配一个slab，并初始化.

相关代码参见: DefaultSlabsImpl.slabs_init  方法.


####jcache 内存结构图1
![slabclass和slab、item以及free list之间的关系](https://github.com/MyCATApache/Mycat-JCache/blob/master/doc/res/slabs.png)
####jcache 内存结构图2
![](https://github.com/MyCATApache/Mycat-JCache/blob/master/doc/res/slabs1.png)

为item分配合适的chunk
=====
![](https://github.com/MyCATApache/Mycat-JCache/blob/master/doc/res/item.png)

#### 分配一个item
1. 分配一个item 时,会先检查空闲列表中，是否有空闲的chunk,如果有就从空闲列表中获取.
2. 如果没有,说明预分配的slab 已经用完,需要新分配一个slab.
3. 如果分配成功,初始化这个slab,并将切割出来的chunk 放入到 空闲列表中.
4. 从空闲列表中取出一个chunk,分配给item.
相关代码参见:DefaultSlabsImpl.slabs_alloc 方法.

#### 释放一个item
1.当item 的引用计数recount=0 的时候,item会被释放掉.
2.释放item后，对应的chunk会被放进空闲列表中.
相关代码参见:DefaultSlabsImpl.slabs_free 方法.
