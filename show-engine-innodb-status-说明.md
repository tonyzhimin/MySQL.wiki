*************************** 1. row ***************************

  Type: InnoDB
  
  Name: 
  
Status: 

=====================================


2017-12-30 08:59:40 0x7f1b98061700 INNODB MONITOR OUTPUT


=====================================

Per second averages calculated from the last 3 seconds


#于上次Innodb 打印监视器输出之间的时间间隔


-----------------
BACKGROUND THREAD
#显示主后台线程完成的工作
-----------------
srv_master_thread loops: 2 srv_active, 0 srv_shutdown, 1066 srv_idle

#srv_master_thread loops: master线程的循环次数

#srv_active 激活的次数 0

#srv_shutdown 停止的次数


srv_master_thread log flush and writes: 1068

#主线程日志刷新和写入的次数


----------

SEMAPHORES

#锁信息

----------

OS WAIT ARRAY INFO: reservation count 29

#全局等待数组信息

OS WAIT ARRAY INFO: signal count 29

#收到的通知次数

RW-shared spins 0, rounds 4, OS waits 2

#表示共享读锁期间读写锁等待的个数

#rounds 表示循环迭带的个数

#OS waits 系统调用的等待个数


RW-excl spins 0, rounds 0, OS waits 0

#表示排他锁期间 读写锁等待的个数

RW-sx spins 0, rounds 0, OS waits 0


Spin rounds per wait: 4.00 RW-shared, 0.00 RW-excl, 0.00 RW-sx

------------

TRANSACTIONS

#事物信息

------------

Trx id counter 15363

#下一个事物号

Purge done for trx's n:o < 0 undo n:o < 0 state: running but idle

#所有编号小于x的事物都已经在历史记录列表中清楚

History list length 0

#历史列表的长度


LIST OF TRANSACTIONS FOR EACH SESSION:

---TRANSACTION 421231768282960, not started

0 lock struct(s), heap size 1136, 0 row lock(s)

--------

FILE I/O

#innodb 用于执行各种类型的I/O 的线程信息

--------

I/O thread 0 state: waiting for completed aio requests (insert buffer thread)

#插入缓冲线程

I/O thread 1 state: waiting for completed aio requests (log thread)

#日志线程

I/O thread 2 state: waiting for completed aio requests (read thread)

#4个异步读线程

I/O thread 3 state: waiting for completed aio requests (read thread)

I/O thread 4 state: waiting for completed aio requests (read thread)

I/O thread 5 state: waiting for completed aio requests (read thread)

I/O thread 6 state: waiting for completed aio requests (write thread)

#4个异步写线程

I/O thread 7 state: waiting for completed aio requests (write thread)

I/O thread 8 state: waiting for completed aio requests (write thread)

I/O thread 9 state: waiting for completed aio requests (write thread)

Pending normal aio reads: [0, 0, 0, 0] , aio writes: [0, 0, 0, 0] ,

#每个读写线程状态（前面4个是读 后面4个是写）

 ibuf aio reads:, log i/o's:, sync i/o's:
 
 #插入缓冲线程的状态,每秒日志IO状态,IO同步的状态
 
Pending flushes (fsync) log: 0; buffer pool: 0

 #文件同步的日志状态,缓冲池的个数
 
489 OS file reads, 56 OS file writes, 7 OS fsyncs

#读了多少个文件,系统写了多少个文件,系统同步了多少个文件

0.00 reads/s, 0 avg bytes/read, 0.00 writes/s, 0.00 fsyncs/s

#每秒读的信息,平均每秒读的字节数,每秒写入的信息,每秒同步的信息

-------------------------------------

INSERT BUFFER AND ADAPTIVE HASH INDEX

#innodb 插入缓冲区的状态

ADN

#innodb 自适应hash索引状态

-------------------------------------

Ibuf: size 1, free list len  0, seg size 2, 0 merges

#innodb insert buffer 

#size 表示当前大小

#free list len  空闲列表的长度 

#seg size 文件段中已分配段的个数

#merges 合并页的个数

merged operations: 

#插入缓存

 insert 0, delete mark 0, delete 0
 
 #insert 插入缓冲的次数 
 
 #delete mark 标记为已删除的次数 
 
 #delete 表示purge的次数(删除)
 
discarded operations:

 insert 0, delete mark 0, delete 0
 
 #insert 有多少个insert buffer被丢弃, 
 
 #delete mark 有多少个insert buffer被标记为已删除 
 
 #delete ,purge多少个insert buffer
 
Hash table size 34679, node heap has 0 buffer(s)

Hash table size 34679, node heap has 0 buffer(s)

Hash table size 34679, node heap has 0 buffer(s)

Hash table size 34679, node heap has 0 buffer(s)

Hash table size 34679, node heap has 0 buffer(s)

Hash table size 34679, node heap has 0 buffer(s)

Hash table size 34679, node heap has 0 buffer(s)

Hash table size 34679, node heap has 0 buffer(s)

#自适应哈稀索引单元格的数量与预留缓冲结构的数量

0.00 hash searches/s, 0.00 non-hash searches/s

#使用哈稀索引的数量

#与不能使用哈稀索引时向下搜索B树索引的次数

---
LOG
#Innodb日志的信息
---

Log sequence number 40471356

#显示当前的log 序列号

Log flushed up to   40471356

#刷新到日志重做日子的lsn

Pages flushed up to 40471356
#写入磁盘的脏页的lsn记录

Last checkpoint at  40471347

#刷新到磁盘的lsn

0 pending log flushes, 0 pending chkp writes

#当前挂起的日志读写操作 
#
10 log i/o's done, 0.00 log i/o's/second
#日志操作的统计和每秒i/o数

----------------------
BUFFER POOL AND MEMORY
#读取和写入的统计信息
----------------------
Total large memory allocated 137428992

#显示分配总内存大小

Dictionary memory allocated 410445

#数据字典内存分配

Buffer pool size   8192

#访问缓冲池unzip_LRU list页面的总数。

Free buffers       7719

#分配给缓冲池的页面总页数

Database pages     473

#缓冲池LRU list的页面总页数

Old database pages 0

#缓冲池旧LRU sublist的页面总大小

Modified db pages  0

#在缓冲池中已经修改了的页数，所谓脏数据

Pending reads      0

#等待在缓冲池中读取的缓冲池页数。

Pending writes: LRU 0, flush list 0, single page 0

#将要从LRU list底部写入的缓冲池中的旧脏页数
#在checkpoint期间要刷新的缓冲池页数
#在缓冲池中写入挂起的独立页的数目。

Pages made young 0, not young 0

#在缓冲池LRU list中年轻的总页数
#在缓冲池LRU列表中不年轻的页面总数

0.00 youngs/s, 0.00 non-youngs/s

#每秒youngs和no-youngs这2类操作的次数

Pages read 438, created 35, written 39

#显示了从缓冲池读取的总页数  创建 写入 总页

0.00 reads/s, 0.00 creates/s, 0.00 writes/s 

#对应上一行的每秒 read creates writer次数

No buffer pool page gets since the last printout

#显示缓冲池的命中率

Pages read ahead 0.00/s, evicted without access 0.00/s, Random read ahead 0.00/s

#显示了子页面预读，随机预读的每秒页数


LRU len: 473, unzip_LRU len: 0

#缓冲池lur list的页面总大小，缓冲池unzip_lru list的页面总大小

I/O sum[0]:cur[0], unzip sum[0]:cur[0]

#50秒内访问缓存池lru list页面总数
#访问的缓存池lru list页面的总数
#访问缓冲池unzip_LRU list页面的总数。
#访问缓冲池unzip_LRU list页面的总数。
--------------
ROW OPERATIONS
#显示主线程正在执行的操作
--------------

0 queries inside InnoDB, 0 queries in queue

#显示innodb内核有多少线程，队列中有多少个线程

0 read views open inside InnoDB

#显示多少打开的innodb读视图

Process ID=1272, Main thread ID=139756423870208, state: sleeping

Number of rows inserted 0, updated 0, deleted 0, read 9

#显示多少行被插入 更新和删除 读取

0.00 inserts/s, 0.00 updates/s, 0.00 deletes/s, 0.00 reads/s

#显示对应上一行的每秒平均值
----------------------------
END OF INNODB MONITOR OUTPUT
#如果看不到这行输出，可能有大量事物或者一个大的死锁截断了输出信息
============================