使用wait和notifyAll实现

```

package com.inno.bwm.testcases;

import java.util.Random;

/**
 * Created by yamingd on 12/10/15.
 */
public class ProducerConsumer01 {

    public class Counter {
        private boolean hasValue = false;
        private long value = 0;
        private Random random = new Random(5);

        public synchronized void setValue(){
            while (hasValue){
                try {
                    wait();
                } catch (InterruptedException e) {

                }
            }

            this.value = random.nextInt();
            try {
                Thread.sleep(100 * random.nextInt(5));
            } catch (InterruptedException e) {

            }
            hasValue = true;
            System.out.println("new Value: " + this.value);
            notifyAll();
        }

        public synchronized long getValue(){
            while (!hasValue){
                try {
                    wait();
                } catch (InterruptedException e) {

                }
            }

            long tmp = this.value;

            try {
                Thread.sleep(100 * random.nextInt(5));
            } catch (InterruptedException e) {

            }

            hasValue = false;
            notifyAll();
            return tmp;
        }
    }

    public class Producer01 implements Runnable{

        private Counter counter;
        private volatile boolean stopped = false;

        public Producer01(Counter counter) {
            this.counter = counter;
        }

        public boolean isStopped() {
            return stopped;
        }

        public void setStopped(boolean stopped) {
            this.stopped = stopped;
        }

        @Override
        public void run() {
            while (!stopped){
                counter.setValue();
            }
            System.out.println("Producer Stopped.");
        }
    }

    public class Consumer01 implements Runnable{
        private Counter counter;
        private volatile boolean stopped = false;

        public Consumer01(Counter counter) {
            this.counter = counter;
        }

        public boolean isStopped() {
            return stopped;
        }

        public void setStopped(boolean stopped) {
            this.stopped = stopped;
        }

        @Override
        public void run() {
            while (!stopped){
                long value = counter.getValue();
                System.out.println("Get Value: " + value);
            }

            System.out.println("Consumer Stopped.");
        }
    }

    public void start(){
        Counter counter = new Counter();
        Producer01 producer01 = new Producer01(counter);
        Consumer01 consumer01 = new Consumer01(counter);

        new Thread(consumer01).start();
        new Thread(producer01).start();

        try {
            Thread.sleep(6 * 10 * 1000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }

        producer01.setStopped(true);
        consumer01.setStopped(true);

    }

    public static void main(String[] args){
        new ProducerConsumer01().start();
    }

}


```

使用BlockingQueue实现
```
/**
 * Created by yamingd on 12/10/15.
 */
public class ProducerConsumer02 {

    public class Counter {

        private BlockingQueue<Integer> queue = new LinkedBlockingQueue<Integer>();

        public void setValue(int value){

            try {
                queue.put(value);
            } catch (InterruptedException e) {

            }

            //hasValue = true;
            System.out.println("new Value: " + value);
            //notifyAll();

        }

        public long getValue(){

            int tmp = 0;
            try {
                tmp = queue.take();
            } catch (InterruptedException e) {
                e.printStackTrace();
            }

            return tmp;

        }
    }

    public class Producer01 implements Runnable{

        private Counter counter;
        private Random random = new Random();
        private volatile boolean stopped = false;

        public Producer01(Counter counter) {
            this.counter = counter;
        }

        public boolean isStopped() {
            return stopped;
        }

        public void setStopped(boolean stopped) {
            this.stopped = stopped;
        }

        @Override
        public void run() {
            while (!stopped){
                counter.setValue(random.nextInt());
            }
            System.out.println("Producer Stopped.");
        }
    }

    public class Consumer01 implements Runnable{
        private Counter counter;
        private volatile boolean stopped = false;

        public Consumer01(Counter counter) {
            this.counter = counter;
        }

        public boolean isStopped() {
            return stopped;
        }

        public void setStopped(boolean stopped) {
            this.stopped = stopped;
        }

        @Override
        public void run() {
            while (!stopped){
                long value = counter.getValue();
                System.out.println("Get Value: " + value);
            }

            System.out.println("Consumer Stopped.");
        }
    }

    public void start(){
        Counter counter = new Counter();
        Producer01 producer01 = new Producer01(counter);
        Consumer01 consumer01 = new Consumer01(counter);

        new Thread(consumer01).start();
        new Thread(producer01).start();

        try {
            Thread.sleep(6 * 10 * 1000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }

        producer01.setStopped(true);
        consumer01.setStopped(true);

    }

    public static void main(String[] args){
        new ProducerConsumer01().start();
    }

}
```