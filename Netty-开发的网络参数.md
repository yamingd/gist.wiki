# JVM参数
```
set CLASSPATH=.
nohup java -server -Xmx6G -Xms6G -Xmn600M -XX:PermSize=50M -XX:MaxPermSize=50M -Xss256K -XX:+DisableExplicitGC -XX:SurvivorRatio=1 -XX:+UseConcMarkSweepGC -XX:+UseParNewGC -XX:+CMSParallelRemarkEnabled -XX:+UseCMSCompactAtFullCollection -XX:CMSFullGCsBeforeCompaction=0 -XX:+CMSClassUnloadingEnabled -XX:LargePageSizeInBytes=128M -XX:+UseFastAccessorMethods -XX:+UseCMSInitiatingOccupancyOnly -XX:CMSInitiatingOccupancyFraction=80 -XX:SoftRefLRUPolicyMSPerMB=0 -XX:+PrintClassHistogram -XX:+PrintGCDetails -XX:+PrintGCTimeStamps -XX:+PrintHeapAtGC -Xloggc:gc.log -Djava.ext.dirs=lib com.test.server.HttpChunkedServer 8000 >server.out 2>&1 &

```

# Links

http://zhumeng8337797.blog.163.com/blog/static/10076891420129155535790/
 
http://blog.sina.com.cn/s/blog_65d069c60100zzxv.html
 
/sbin/sysctl -p
 
http://www.blogjava.net/yongboy/archive/2013/05/13/399203.html

http://blog.csdn.net/a351945755/article/details/19566399

# limits.conf
```
#/etc/security/limits.conf
 
*	soft nofile 1048576
*	hard nofile 1048576
```

# sysctl.conf
```
#/etc/sysctl.conf
 
fs.file-max = 1048576
net.ipv4.ip_local_port_range = 1024 655350
net.ipv4.tcp_mem = 786432 2097152 3145728
net.ipv4.tcp_rmem = 4096 4096 16777216
net.ipv4.tcp_wmem = 4096 4096 16777216
 
net.ipv4.tcp_tw_reuse = 1
net.ipv4.tcp_tw_recycle = 1
net.ipv4.tcp_syncookies = 1
net.ipv4.tcp_fin_timeout = 30
net.ipv4.tcp_keepalive_time = 1200
net.ipv4.tcp_max_syn_backlog = 8192
net.ipv4.tcp_max_tw_buckets = 5000

```

http://www.cnblogs.com/lulu/p/4149312.html
