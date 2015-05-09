
总体而言，一个I/O操作涉及到如下步骤或事件:
 
1. 应用程序启动一个I/O操作请求（向内核）
2. 内核响应请求，并开始准备数据（系统内存区）
3. 数据准备后，如何通知应用进程？（用户区和系统区如何交互？）
4. 应用进程收到I/O准备好的通知，请求拷贝数据到用户区（数据拷贝）
5. 数据拷贝完成，则I/O操作完成
 
http://blog.csdn.net/colzer/article/details/8169075

http://blog.csdn.net/hguisu/article/details/7453390