
http://docs.oracle.com/javase/7/docs/api/java/util/concurrent/CyclicBarrier.html
 
CyclicBarrier用来实现线程间的协调、依赖等待。
 
1. 实现工作线程在完成任务后通知主线程，直到所有线程都声明是完成得。这样主线程就开始下一步的工作。

2. 可重置、重用

3. 使用all-or-none策略来控制工作线程的状态。
   只要有一个线程发现中断、失败、超时，其他等待的工作线程全部被终止

4. 常用方法:
 * await() 通知主线程任务已完成
