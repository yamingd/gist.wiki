https://mariadb.com/kb/en/mariadb/change-master-to/#master_connect_retry

# 检查配置

检测master/slave的replication是否正常
 
master：

```
mysql> show master logs;
mysql> show master status \G;
mysql> show processlist\G;
# more /var/log/mysqld.log
```

slave：

```
mysql> show processlist\G;
mysql> show slave status\G;
# more /var/log/mysqld.log
```

然后在主库创建表，在从库查看，并观察错误log

# 主节点

```
# Replication Master Server (default)
# binary logging is required for replication
log-bin=mysql-bin
log-error=mysqld-error.log
# binary logging format - mixed recommended
binlog_format=mixed
binlog-do-db=ym_test
# required unique id between 1 and 2^32 - 1
# defaults to 1 if master-host is not set
# but will not function as a master if omitted
server-id	= 1

```

# 主节点准备

```
mysql> grant replication slave on *.* to 'rep2'@'localhost' identified by 'rep2';
mysql> flush tables with read lock;
Query OK, 0 rows affected
 
mysql> show master status;
+------------------+----------+--------------+------------------+
| File             | Position | Binlog_Do_DB | Binlog_Ignore_DB |
+------------------+----------+--------------+------------------+
| mysql-bin.000002 |     1999 | ym_test      |                  |
+------------------+----------+--------------+------------------+
1 row in set
 
mysql> show master status;
+------------------+----------+--------------+------------------+
| File             | Position | Binlog_Do_DB | Binlog_Ignore_DB |
+------------------+----------+--------------+------------------+
| mysql-bin.000002 |     1999 | ym_test      |                  |
+------------------+----------+--------------+------------------+
1 row in set
 
mysql> unlock tables;
Query OK, 0 rows affected
 ```

需要记下上面的mysql-bin.000002 和 1999
拷贝主节点的库备份数据到slave节点进行恢复操作

# 从节点配置

```
server-id       = 2
#记录更详细的错误信息
log-warnings
log-error=mysqld-error.log
 
#该选项让slave只允许来自slave线程或具有SUPER权限的用户的更新。可以确保slave的数据一致性。
read-only
 
#默认值为1，自动清空不需要的rely-log；最好自己定制清空策略
relay-log-purge=0
relay-log=relay.log
relay-log-index=relay-log.index
max-relay-log-size=1024M
relay-log-info-file=relay-log.info
 
#只复制ym_test数据库
replicate-do-db=ym_test
 
#在第一次配置要使用这个，slave启动时不启动从服务器线程
skip-slave-start
 
#AUTO_INCREMENT列值的起点，影响到在复制设置中可以有多少主服务器
auto_increment_offset=2
 
#控制列值增加的间隔
auto_increment_increment=1

```

# 从节点操作

确保mysql是停机的。
正常启动mysql后，操作如下

```
mysql> show master status;
mysql> change master to master_host='127.0.0.1', master_port=3306, master_log_file='mysql-bin.000002', master_log_pos=1999, master_user='rep2', master_password='rep2', master-connect-retry=60;
mysql> start slave;
mysql> stop slave; 停止slave
```