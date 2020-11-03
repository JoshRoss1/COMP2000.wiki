# Threads
### How to Write Threads

### Advantages
* Good for reactive and real time systems
* Used to make applications that are responsive to user input
* Allow servers to handle multiple clients at the same time
* Take advantage or multiple cores in a cpu
* Supports more effective decoupling between objects
### Disadvantages
* Multiply threaded code that becomes far more complex to write, debug and understand over single threaded code
* Threads execute independantly and their order of execution is non-deterministic. (There is no order)
* Cooperation between threads often becomes complicated, introducing issues of thread safety.
* If two threads cooperate closely, it is difficult to debug them in isolation of one another.
* Bugs in threaded code can be hard to reproduce and diagnose
### Thread Safety
A class is thread safe if it behave correctly when accessed from multiple threads, regardless of the scheduling or interleaving of those threads by the runtime, and with no extra synchronisation on the part of calling code.
# State Consistency
The consistency of an object is critical in the objects ability to function. This consistency is determined via consistency conditions with the object becoming fully consistent whenever these consistency conditions are met. With reference to multi-threading, the consistency of an object can be manipulated and have the object set to an inconsistent state. This happens when a method within an object is being executed by one thread, while a separate method within the same object is half way through being executed by a completely different thread. This causes inconsistency as the first object as executing 'old' code before the second thread has a chance to update the code being executed by the first thread.
# Synchronisation Design Pattern (Concurrency)
*** See Locks
# Atomicity Design Pattern (Concurrency)
Atomicity refers to operations that execute instantly within a thread from another threads perspective. Atomic operations cannot be interupted and another thread cannot access the state it is manipulating halfway through the operation. \
Examples:\
A. Assigning the value 23.6 to a variable with type signature volatile double d.\
B. Decrementing a variable of type int.\
C. Assigning an object to a variable of with type signature Object obj.\
D. Executing the method getAndUpdate(LongUnaryOperator op) on an object of type AtomicLong.\
E. Assigning a the value 0 to a variable with type signature long d.\
\
A. Atomic because d is marked as volatile and writing any primitive value into a volatile variable is guaranteed by the JVM to be atomic.\
B. Non-atomic because the process of decrementing any variable is actually made up of three separate operations, read - add 1 - write, and it can be 
   interrupted between any pair of those operations.\
C. Atomic because reading or writing any reference variable is guaranteed to be atomic.\
D. Atomic because this call is guaranteed to be implemented atomically by the contract of the AtomicLong class.\
E. Non-atomic because the reading or writing of 64-bit primitive values is not guaranteed to be atomic.
# Volatile Variables
*** See Cache Image
* Value seen by a thread is always re-read from memory
* Value written by thread is always flushed through to main memory before instruction is complete
* Extra guaruntees about instruction re-ordering.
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
A Fixed Thread Pool can be used to restrict the amount of resources used by a program to execute particular tasks. The thread pool creates a fixed amount of threads (E.g. `ThreadPoolExecutor executor = (ThreadPoolExecutor) Executors.newFixedThreadPool(5);`) and queues forecoming tasks to be executed by the created threads. This approach is beneficial as programmers are able to specify the amount of threads that are to be used in the pool based on their hardware specifications.\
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
This example demonstrates the use of a Fixed Thread Pool. On line 1 a ThreadPoolExecutor creates a pre-existing pool of threads (in this case 5) fixing the amount of resources that are to be used by the program, rather than using an arbitrary amount of resources. Line 2 creates a new CountDownLatch as a starter for all threads to execute. Within the for loop, a set number of 'tasks' are created (10) and are placed in a queue, waiting to be executed by one of the 5 threads that were specified before hand. On line 9, executor.execute is passed a lamba expression contatning all the instructions for the thread to execute. Once the execution has completed, the thread is free to accept another task and begin executing that new task. For example, the first 5 tasks will automatically be taken since the 5 threads are not occupied, then once a thread has completed execution (i.e. reached line 14) it is then able to take the next task from the queue and start executing it. Finally, `executor.shutDown()` frees all threads.
### Scheduled Thread Pool
N/A
### Fork Join Pool
The fork join pattern can be thought of as a reverse tree. The aim of this pattern is to create a multitude of threads that each complete independant tasks and then have those threads reassemble their data to produce a final solution (You can think of the leaves as the forks and the trunk as the final solution). Java provides us with another thread pool known as the ForkJoinPool that is designed for solving fork join problems. 
# Locks
### Reentrant Lock
Reentrant locks are the default primitive lock for Java. It allows for recursive calls within methods as the program can access that method from inside itself. For example:
```
public synchronized void hello(String h){
    System.out.println(h);
    hello(h); //Recursive Call
}

public void test(){
    hello("qwerty");
}
```
In this example, the thread will be able to re-enter the hello function as the lock is a reentrant lock. However if there was a call to the hello function from outside itself such as the call from the function test, the thread executing the function test would not be allowed to access the helo function as it cannot get the lock until the previous thread has released the lock.
***If a thread can't obtain a lock, it goes into a blocked state.