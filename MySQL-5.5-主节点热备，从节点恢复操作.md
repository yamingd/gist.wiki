# 主节点

http://www.percona.com/doc/percona-xtrabackup/2.1/innobackupex/innobackupex_script.html

采用innobackupex热备mysql库(myisam、innodb表)

主节点热备数据到目录 /tmp/xtrabackup 时间戳方式

 ```
[mysql@localhost ~]# innobackupex --user root -password root_sceret /tmp/xtrabackup/

 ```

在输出中注意binlog的位置信息，并记下来，用于后面的从节点创建

# 从节点

http://www.percona.com/doc/percona-xtrabackup/2.1/innobackupex/innobackupex_script.html

采用innobackupex热备mysql库(myisam、innodb表)

把主节点热备的数据拷贝到 /tmp/xtrabackup 时间戳方式

然后恢复
 ```
innobackupex --copy-back /path/to/BACKUP-DIR

```