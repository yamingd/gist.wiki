
http://blog.csdn.net/a43350860/article/details/8134234
 
1. 输出JVM线程快照

   1) 在Linux下 kill -3 <PID>

   ps -ef | grep java 得到<PID>, 也可用jps -v得到<PID>

   2) 在windows下 Ctrl - Break

   3) 在各个操作系统平台，都可以用 JDK 5.0工具包中的 jstack <pid>
