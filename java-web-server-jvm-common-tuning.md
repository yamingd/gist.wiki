
-Xms              initial java heap size

-Xmx	          maximum java heap size

-Xmn	          the size of the heap for the young generation

-XX:PermSize:     initial value

-XX:MaxPermSize:  max value
 
It is good practice with server-side Java applications to set the minimum -Xms and maximum -Xmx heap sizes to the same value.
For efficient garbage collection, the -Xmn value should be lower than the -Xmx value.
 
-server

-XX:+UseConcMarkSweepGC

-XX:+ExplicitGCInvokesConcurrent
 
-XX:+PrintGCDetails

-XX:+HeapDumpOnOutOfMemoryError
 
http://blog.headius.com/2009/01/my-favorite-hotspot-jvm-flags.html

http://stackoverflow.com/questions/1518213/read-java-jvm-startup-parameters-eg-xmx

```
#!/bin/bash

#-------------------------------------------------------------------
#    Bootstrap Script
#-------------------------------------------------------------------

# find Mb home.
CURR_DIR=`pwd`
RESV_HOME=`pwd`

echo $CURR_DIR
cd $CURR_DIR

if [ -z "$RESV_HOME" ] ; then
    echo
    echo Must set RESV_HOME
    echo
    exit 1
fi


for i in $RESV_HOME/lib/*.jar; do
    CLASSPATH=$i:$CLASSPATH;
done

CLASSPATH=$RESV_HOME/classes:$CLASSPATH

DEBUG_INFO=" -Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=n"
DEBUG=""

MAIN_CLASS="com.argo.qpush.publisher.ServerMain";

#MEM_OPTS="-server -Xms8G -Xmx8G -Xmn1G -XX:PermSize=50M -XX:MaxPermSize=50M -Xss256k -Dio.netty.leakDetectionLevel=advanced" ;

MEM_OPTS="-server -Xms1G -Xmx1G -Xmn512m -XX:PermSize=128m -XX:MaxPermSize=512m -Xss256k -Dio.netty.leakDetectionLevel=advanced -Dfile.encoding=UTF-8" ;
JMX_OPTS="-Dcom.sun.management.jmxremote.port=$JMX_PORT -Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote.authenticate=false -Dcom.sun.management.jmxremote.ssl=false -Djava.rmi.server.hostname=127.0.0.1"
TRACE_OPTS="-XX:+PrintClassHistogram -XX:+PrintGCDetails -XX:+PrintGCTimeStamps -XX:+PrintHeapAtGC -XX:+PrintGCApplicationStoppedTime -Xloggc:gc.log -XX:ErrorFile=$LOGDIR/hs_err_%p.log -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=$LOGDIR/"
GC_OPTS="-XX:+DisableExplicitGC -XX:SurvivorRatio=1 -XX:+UseConcMarkSweepGC -XX:+UseParNewGC -XX:+CMSParallelRemarkEnabled -XX:+UseCMSCompactAtFullCollection -XX:CMSFullGCsBeforeCompaction=0 -XX:+CMSClassUnloadingEnabled -XX:LargePageSizeInBytes=128M -XX:+UseFastAccessorMethods -XX:+UseCMSInitiatingOccupancyOnly -XX:CMSInitiatingOccupancyFraction=80 -XX:SoftRefLRUPolicyMSPerMB=0"

DEFAULT_OPTS="$MEM_OPTS $JMX_OPTS $GC_OPTS $TRACE_OPTS -DApp.home=\"$RESV_HOME\""

echo java $DEBUG $DEFAULT_OPTS  -classpath $CLASSPATH  $MAIN_CLASS
java $DEBUG $DEFAULT_OPTS  -classpath $CLASSPATH  $MAIN_CLASS >> stdouterr.log 2>&1 &
```
