# Threads
## How to Write Threads
## Advantages
## Disadvantages
## Thread Lifecycle
## Thread Safety
# State Consistency
# Synchronisation
# Atomicity
# Volatile Variables
# Countdown Latch
Example:
`CountDownLatch stopper = new CountDownLatch(100);`\
Countdown Latches are a concurrency primitive provided by the JAva library (java.util.concurrent.CountDownLatch). It is a versatile tool that can be used for thread synchronization. It can be used as a simple gate that can make a thread wait until a certain number of threads have been completed. For example, a latch initialised to 100 can be used to make a thread wait until 100 threads have finished.
Example:
```
 CountDownLatch latch = new CountDownLatch(100); 
 
 for(int i = 0; i < 100; i++){
    new Thread(() -> {
        System.out.println("Hello World");
        stopper.CountDown();
    }).start();
 }

 latch.await();
 System.out.println("Program has Finished");

```
In this example 100 threads are created and each print out the string "Hello World" when started. After the thread prints out the string, the latch is decremented by 1. This means that each time a thread has finished running the latch is decremented, signalling the end of the thread. The `await()` method causes the current thread to wait until the latch has reached zero unless the thread has been interrupted, throwing InterruptedException. Once the latch reaches 0, the waiting thread is woken up and continues execution until termination.
# Fork-Joint Design Pattern (Concurrency)