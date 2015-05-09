
1. synchronized 关键字，它包括两种用法：synchronized 方法和 synchronized 块
   有两个重要后果，通常是指该代码具有 原子性（atomicity）和 可见性（visibility）
   
2. synchronized 方法：通过在方法声明中加入 synchronized关键字来声明 synchronized 方法
```
   public synchronized void accessVal(int newVal){
      // read, update object state
      // 这个方法拿到的锁是类实例上的锁，不同实例间不存在互斥，同一个实例的调用是互斥的！
      // 相当于 synchronized(this){}
   }
   
   public synchronized static void accessVal2(int newVal){
      // read, update object state
      // 这个方法拿到的锁是类上的锁，任何线程的调用都是互斥的！
      // 相当于 synchronized(StaticDump.class) {}
   }
``` 
  a) synchronized 方法控制对类成员变量的访问：每个类实例对应一把锁，
     每个 synchronized 方法都必须获得调用该方法的类实例的锁方能执行，
     否则所属线程阻塞，方法一旦执行，就独占该锁，直到从该方法返回时才将锁释放，
     此后被阻塞的线程方能获得该锁，重新进入可执行状态
  
  
3. 把代码块声明为 synchronized，
```
   synchronized (lockObject) { 
      // update object state
   }
```
   synchronized 块是这样一个代码块，其中的代码必须获得对象 lockObject （如前所述，可以是类实例或类）的锁方能执行，
   具体机制同前所述。由于可以针对任意代码块，且可任意指定上锁的对象，故灵活性较高。 
   
3.1 synchronized(this)
  核心原理在于：this实例只有一个锁
   a). 当两个并发线程访问同一个对象object中的这个synchronized(this)同步代码块时，一个时间内只能有一个线程得到执行。
       另一个线程必须等待当前线程执行完这个代码块以后才能执行该代码块。
       
   b). 当一个线程访问object的一个synchronized(this)同步代码块时，另一个线程仍然可以访问该object中的非synchronized
   
   c). 当一个线程访问object的一个synchronized(this)同步代码块时，
       其他线程对object中所有其它synchronized(this)同步代码块的访问将被阻塞。
       
   d). 当一个线程访问object的一个synchronized(this)同步代码块时，
       它就获得了这个object的对象锁。结果，其它线程对该object对象所有同步代码部分的访问都被暂时阻塞
 
4. Lock对象
   private byte[] lock = new byte[0]; // 特殊的instance变量， 经济而实惠
 
5. 搞清楚synchronized锁定的是哪个对象，就能帮助我们设计更安全的多线程程序
