
1.概要

1) 每张表有3个文件。.frm表结构, .myd表数据文件, .myi表索引文件；

2) 默认每张表的行数上限是2**32；

3) 默认每张表的索引个数是64, 每个索引可包含的列最多是16列；--with-max-indexes=N修改索引上限

4) 索引key最大不能超过1000bytes

5) MyISAM会自动合并(删除记录时)和扩充数据存储块(新增记录时)

6) 可以把.myd和.myi文件分开存放到不同的磁盘，来提升性能(create table 时设定data directory, index directory)

7) BLOB和Text字段也可索引，但不推荐

8) NULL值也可索引，每个key占0或1个bytes

9) VARCHAR和CHAR列的长度不能超过64KB
 
2. 启动参数

1) bulk_insert_buffer_size 是按线程设置的

2) --delay-key-write启用的话，用启动进程访问同一张表的时候，可能损坏索引。

3) --myisam-recover来修复表
 
3. 索引

1) 使用B-Tree结构

2) 单个索引文件估算 (key_length+4)/0.67
 
4. 表存储格式
 
通常使用命令OPTIMIZE TABLE or myisamchk -r.去整理表存储。

整理前可通过myisamchk -ei 获取状态统计信息
 
1) 定长（默认）

a. 当表不包含变长字段(varchar, varbinary, blob, text)

b. 读取速度最快，数据最安全, 易于检查损坏行和恢复

c. 当表包含varchar, varbinary时，会自动填充数据来使用定长存储模式，但是当包含blob, text时就不能了！

d. 会消耗比较多的磁盘空间
 
2) 动态

a. 当行不断增长，行会给分割存储，形成碎片（需要整理）

b. 不易于恢复

c. 行大小计算 http://dev.mysql.com/doc/refman/5.0/en/dynamic-format.html
 
4) 压缩

a. 只读模式, 用myisampack制作，用myisamchk解压

b. 不能insert、add数据，但DDL还可以执行，truncate也可以
 
5. 数据损坏事故
 
1) 事故触发

a. 在数据写入过程中，kill了mysqld进程

b. 操作系统故障，硬件故障

c. myisamchk和其他进程同时在修改同一张表的数据
 
2) 事故现象

a. Incorrect key file for table: '...'. Try to repair it

b. select操作检索不到记录和返回记录不完整
 
3) 事故处理

a. 检查CHECK TABLE

b. 修复REPAIR TABLE

c. 检查restarted mysqld message in the error log
 
6. 表未正确关闭事故

1) 在拷贝MyISAM表前，要执行LOCK TABLES and FLUSH TABLES.

2) 在执行myisamchk --recover or myisamchk --update-state 时，一定要停止mysqld
