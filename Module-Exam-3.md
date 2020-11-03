# Threads
## How to Write Threads
## Advantages
## Disadvantages
## Thread Lifecycle
## Thread Safety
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
    `new Thread(() -> {
        stopper.CountDown();
    }).start();
 }

 latch.await();
```
The `await()` method causes the current thread to wait until the CountDownLatch has reached zero via invoking the `CountDown()` method unless the thread has been interrupted, throwing InterruptedException.