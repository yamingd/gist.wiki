
http://docs.oracle.com/javase/7/docs/api/java/util/concurrent/locks/ReentrantLock.html
 
1  ReentrantLock 被作为 Java 语言中 synchronized 功能的替代，
   它具有相同的内存语义、相同的锁定，但在争用条件下却有更好的性能
 
2 代码实例
```
   class X {
   private final ReentrantLock lock = new ReentrantLock();
   // ...
 
   public void m() {
     lock.lock();  // block until condition holds
     try {
       // ... method body
     } finally {
       lock.unlock()
     }
   }
 }
```
   一定要在finally快释放锁！这个也是使用synchronized的优势，不用担心何时释放锁!
 
3. 意义
   它有一个与锁相关的获取计数器，如果拥有锁的某个线程再次得到锁，那么获取计数器就加1，然后锁需要被释放两次才能获得真正释放。
   这模仿了 synchronized 的语义；如果线程进入由线程已经拥有的监控器保护的 synchronized 块，就允许线程继续进行，
   当线程退出第二个（或者后续） synchronized 块的时候，不释放锁，
   只有线程退出它进入的监控器保护的第一个 synchronized 块时，才释放锁。
 
4. synchronized 版本在处理任何类型的争用时，表现都相当差，而 Lock 版本在调度的开支上花的时间相当少，
   从而为更高的吞吐率留下空间，实现了更有效的 CPU 利用.
   
5. 条件变量
```
   private ReentrantLock pauseLock = new ReentrantLock();
   private Condition unpaused = pauseLock.newCondition();
```	
   unpaused条件变量提供的方法( await 、 signal 和 signalAll )
   和 Object的线程通知交互方法( wait() 、 notify() 和 notifyAll() )
``` 
   public void before(){
        pauseLock.lock();
	try {
		while (isPaused)
			unpaused.await();
	} catch (InterruptedException ie) {
		t.interrupt();
	} finally {
		pauseLock.unlock();
	}
	// run task 
   }
   
   public void doPause(){
       pauseLock.lock();
	try {
		isPaused = true;
	} finally {
		pauseLock.unlock();
	}
   }
   
   public void resume() {
	pauseLock.lock();
	try {
		isPaused = false;
		unpaused.signalAll();
	} finally {
		pauseLock.unlock();
	}
   }
```