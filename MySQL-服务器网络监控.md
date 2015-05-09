
https://github.com/Lowercases/tcprstat

http://www.percona.com/docs/wiki/tcprstat:start

http://blog.csdn.net/wyzxg/article/details/8609981

http://blog.csdn.net/wyzxg/article/details/8626814
 
```
./tcprstat -p 1588 -t 1 -n 0 -l 10.10.10.121
 
./tcprstat -p 1588 -t 1 -n 0 -l `/sbin/ifconfig | grep 'addr:[^ ]\+' -o | cut -f 2 -d : | xargs echo | sed -e 's/ /,/g'`

```