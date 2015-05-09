
1. 执行wait操作的线程，可以被其他线程调用监视对象的notify()或notifyAll()方法来唤醒。
   而sleep不能唤醒，仅能interrupt它
 
2. wait, notify, notifyAll操作仅能在同步块内调用
 
   线程1
 ```
   Object mon = ...;
   synchronized (mon) {
       mon.wait();
   } 
 ```  
   线程2   
 ```
   synchronized (mon) { 
      mon.notify(); 
   }
  ```

3. start vs run
   start方法会异步调用run方法，若直接调用run方法的话，则是顺序执行的。
   
   //顺序执行run
```
   Thread one = new Thread();
   Thread two = new Thread();
   one.run();
   two.run(); 
```   
   //异步执行run
```
   Thread one = new Thread(); 
   Thread two = new Thread();
   one.start();
   two.start();
```