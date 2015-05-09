
1. 锁(Lock) 

   共享锁(Shared for select), 独享锁(exclusive for update or delete)，IS, IX
 
2. 事务级别

   REPEATABLE READ, READ COMMITTED, READ UNCOMMITTED, SERIALIZABLE

   The limit of 1023 concurrent data-modifying transactions has been raised in MySQL 5.5 and above. 

   The limit is now 128 * 1023 concurrent transactions that generate undo records
   
3. 一致性读（Consistent Nonlocking Reads，multi-versioned concurrency control.）

   http://dev.mysql.com/doc/refman/5.1/en/innodb-consistent-read.html

   配合事务级别，得到不一样的数据读取结果

   即是普通的不带锁的select操作
   
1)REPEATABLE READ (默认)

  会话只看到发起select语句的时间点的数据快照，后面其他请求发起的操作(delete, update, insert)产生的变化都看不到。直到会话commit后

  需要依赖主键和唯一索引来做数据查重
   
2)READ COMMITTED

  可以看到其他并发的delete, update, insert的操作结果
 
3)带锁的select

  阻塞select操作，直到其他并发的delete, update, insert操作提交完成
   
   
4. 带锁的select

1) SELECT ... LOCK IN SHARE MODE

   本session读数据，其他session也可以读，但不可以update, delete相同的行。
   若读的时候，其他session正在update, delete相同的行，则本session必须等待其他session提交完成，才可以读取。
   这样本session永远读到最新的数据，但是是一个阻塞的。
   
2) SELECT ... FOR UPDATE

   读取最新的数据，并在行上设置【独享锁】
   其他session不再允许update, delete, 带锁的select 在相同的行。
   只在autocommit=0时生效
   # SELECT counter_field FROM child_codes FOR UPDATE;
   # UPDATE child_codes SET counter_field = counter_field + 1;
   
以上可以用于保证数据一致性, 例如主从记录。
# http://dev.mysql.com/doc/refman/5.1/en/innodb-locks-set.html
 
5. 死锁检查

  http://www.cnblogs.com/dongqingswt/p/3475469.html
 
6 "dead" row

  InnoDB仅标记要删除的记录。等待purge thread实际执行删除操作
  
7 表和索引结构(Table and Index Structure)

1) .frm: 表定义信息，不能简单地在数据库服务器间移动;

   .ibd: 表数据

2) 聚集索引(Clustered Index): 会存储行数据

   a. 若有PK, 则用PK作为聚集索引

   b. 若没有，则使用不存在NULL值的唯一索引作为聚集索引

   c. 若以上都不能满足，则自动以rowId为聚集索引

   d. 索引key和key对应的数据在同一个page, 会加快读取速度，不同与MyISAM引擎(key和数据分开存储)

3) 辅助索引(Secondary Index): 所有非聚集索引统称为聚集索引

   a. 把PK和索引字段一起存储在索引文件

   b. 建议PK字段大小要谨慎选择

4) 索引使用B-Tree结构

   a. 每个索引页默认为16K。InnoDB会预留1KB的空间用于未来的update, insert。

   b. 不要修改索引页的大小。

   c. 若数据是顺序插入(PK的值判断)，则索引页可达到15/16满，否则是[1/2, 15/16]满。
      推荐PK字段为自增或能满足是单调的。

   d. 辅助索引的key通常是不唯一、随机的。这样在新增索引时会造成非常多的随机I/O操作。而聚集索引就不会了。
      所以在选择辅助索引字段时，要考虑字段值的单调性或唯一性。越单调，越唯一越好！

5) 辅助索引缓冲池(insert buffer, buffer pool)

   新增索引，会首页定位索引页，若在buffer pool. 则直接写入索引页，否则写入insert buffer结构中。
   定时合并insert buffer和索引页，这样就减少I/O操作了。如有非常多的合并操作，这个时候I/O操作会迅速增加

6) 自适应的Hash索引

   Hash索引为那些小记录的表而设计。InnoDB能够监测到索引的使用情况，然后判断能否用这部分索引构建Hash索引，用key的前缀等。

7) 行物理结构

   a.默认使用COMPACT方式存放。可用show table status查看

   b.Internally, InnoDB attempts to store UTF-8 CHAR(N) columns in N bytes by trimming trailing spaces. 
   (With REDUNDANT row format, such columns occupy 3 × N bytes.)

   c.record header contains a bit vector for indicating NULL columns. 
     If the number of columns in the index that can be NULL is N, the bit vector occupies CEILING(N/8) bytes. (For example, if there are anywhere from 9 to 15 columns that can be NULL, the bit vector uses two bytes.) 
     
8. 表空间管理

0) 每张表有.frm, .ibd, .ibd_log三个文件

1) TRUNCATE TABLE, OPTIMIZE TABLE, 

2) 对于blob, text字段的表，可以使用dynamic row format存储来提高存储效率

3) innodb_file_per_table: 

   a. 容易恢复，备份数据，监测数据大小；

   b. 结合innodb_flush_method=O_DIRECT可以提高吞吐量；

   c. 存储最多达到64TB单表空间；

   d. 多表操作时，可能会增加fsync操作次数。

   e. mysqld必须为每个表分配fd, 在表非常多的时候，需要考虑这个fd的消耗

   f. 磁盘碎片可能增多

   d. innodb_autoextend_increment设置无效；innodb会按照4MB增长

   h. 在不同库间移动ibd文件: RENAME TABLE db1.tbl_name TO db2.tbl_name;
 
9. 表管理

0) SHOW TABLE STATUS FROM test LIKE 'customers'

1) lower_case_table_names=1

2) 最多1000列，最多64个索引，行大小不能超过65,535 bytes;

   The default database page size in InnoDB is 16KB.
   InnoDB has a limit of 1023 concurrent transactions;
 
10. Disk I/O

1) InnoDB使用多线程I/O (模拟异步I/O: simulated asynchronous disk I/O)

2) 在顺序读的时候，会预读数据到内存；在随机读的时候，会重发I/O操作给OS.

3) InnoDB使用doublewrite技术来保证数据一致、完整性。
   doublewrite在把数据写入到数据文件前，先写入到doublewrite buffer中，直到完全写完后，才写入数据文件。

4) 数据页组成数据片。每个数据页(page)大小为16KB, 每个数据片(segment)大小为1M(64页)

5) 数据物理存储时，如数据能连续存放在一起，则I/O读写性能比较好
 
10. 表碎片整理

0) 可以观察查询的索引扫描时间的长短来判断是否需要做碎片整理。通常是实际执行时间比估算时间长许多的时候，就要做了。

1) 定期整理碎片：alter table _table_name engine=INNODB

2) 可通过重建表来整理碎片
 
11 性能调优

0) 使用自增字段来作为PK, 避免浪费索引空间

1) 在字段长度不定的，也可为NULL的（特别是NULL比较多的情况下）情况下，使用varchar存储会优于char(N)存储
   char(N)是固定长度存储。

2) 将多个事务联合一起，避免多次I/O Flush操作

3) innodb_buffer_pool_size 设置为一个合适的值(<=80% 物理内存)，来减少I/O读写操作

4) 避免大量的insert的回滚操作，这个时候需要依靠buffer pool来降低I/O操作

5) innodb_flush_method

6) top观察CPU的消耗，若在70%以下，则可能在磁盘上

7) 日志文件大小，可以等于buffer pool大小是最好的

8) autocommit, unique_checks, foreign_key_checks 这几个标记对导入大量数据的影响

9) 查询缓存(query_cache_type, query_cache_size)
