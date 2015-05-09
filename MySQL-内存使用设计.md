
MySQL 内存使用设计到10多个参数，都是性能影响的因数。归类如下：
 
Join: 表做left join, right join操作时使用

Tmp: 查询做order by, group by 时使用

Net: 网络传输时使用

Read: 顺序或随机读取数据时使用

Insert: 批量插入

Connection: 管理客户端链接时使用

Binlog: 写出DML, DDL操作的变更日志时使用

Query: 查询缓存

Table Open: 表打开句柄缓存

Table Def: 表定义信息缓存
