# Threads
### How to Write Threads
### Advantages
### Disadvantages
### Thread Lifecycle
### Thread Safety
# State Consistency
# Synchronisation Design Pattern (Concurrency)
# Atomicity Design Pattern (Concurrency)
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
In this example 100 threads are created and each print out the string "Hello World" when started. After the thread prints out the string, the latch is decremented by 1. This means that each time a thread has finished running the latch is decremented, signalling the end of the thread. The `await()` method causes the current thread to wait until the latch has reached zero unless the thread has been interrupted, throwing InterruptedException. Once the latch reaches 0, the waiting thread is woken up and continues execution until termination. The above example is a form of a **fork-join** pattern.
# Thread Pools
### Fixed Thread Pool
***Number of Threads Depends on Hardware
Example:
```
1.        ThreadPoolExecutor executor = (ThreadPoolExecutor) Executors.newFixedThreadPool(5);
2.        CountDownLatch starter = new CountDownLatch(1);
3.        
4.        for (int i = 1; i <= 10; i++) 
5.        {
6.            int taskNum = i;
7.            System.out.printf("Create task %d.%n", taskNum);
8.
9.             executor.execute(() -> {
10.                try {
11.                    starter.await();
12.                    System.out.printf("Executing task %d.%n", taskNum);
13.                    TimeUnit.SECONDS.sleep(5);
14.                    System.out.printf("Task %d completed.%n", taskNum);
15.
16.                 } catch (InterruptedException e) {
17.                     e.printStackTrace();
18.                 }
19.            });
20.        }
21.        starter.countDown();
22.        executor.shutdown();
    }
}
```
This example demonstrates the use of a Fixed Thread Pool. On line 1 a ThreadPoolExecutor creates a pre-existing pool of threads (in this case 5) fixing the amount of resources that are to be used by the program, rather than using an arbitrary amount of resources. Line 2 creates a new CountDownLatch as a starter for all threads to execute. Within the for loop, a set number of 'tasks' are created (10) and are placed in a queue, waiting to be executed by one of the 5 threads that were specified before hand. On line 9, executor.execute is passed a lamba expression contatning all the instructions for the thread to execute. Once the execution has completed, the thread is free to accept another task and begin executing that new task. For example, the first 5 tasks will automatically be taken since the 5 threads are not occupied, then once a thread has completed execution (i.e. reached line 14) it is then able to take the next task from the queue and start executing it.
### Scheduled Thread Pool
### Fork Join Pool