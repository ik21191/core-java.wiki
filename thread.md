_**Thread**_: A program can be divided into a number of small processes. Each small process can be addressed as a single thread (a lightweight process). You can think of a lightweight process as a virtual CPU that executes code or system calls. You usually do not need to concern yourself with lightweight processes to program with threads. Multithreaded programs contain two or more threads that can run concurrently and each thread defines a separate path of execution. This means that a single program can perform two or more tasks simultaneously. For example, one thread is writing content on a file at the same time another **thread** is performing spelling check.

In Java, the word thread means two different things.

An instance of **Thread** class.
or, A thread of execution.
An instance of **Thread** class is just an object, like any other object in java. But a thread of execution means an individual "lightweight" process that has its own call stack. In java each thread has its own call stack.

![thread-call-stack](https://github.com/ik21191/core-java/blob/master/staticFiles/thread-call-stack.jpg)

**Object and Class level lock**: https://www.tutorialspoint.com/object-level-lock-vs-class-level-lock-in-java

_**Thread Communication**_
<br/>Reference : https://www.studytonight.com/java/interthread-communication

**Wait and Notify** : https://www.baeldung.com/java-wait-notify

https://www.geeksforgeeks.org/inter-thread-communication-java/

**Spurious wakeup** : http://tutorials.jenkov.com/java-concurrency/thread-signaling.html

**Thread Priority** : https://www.geeksforgeeks.org/java-thread-priority-multithreading/#:~:text=Whenever%20we%20create%20a%20thread,in%20Thread%20class%20for%20priority.

_**Wait and Sleep**_ : http://javaconceptoftheday.com/difference-between-wait-and-sleep-methods-in-java/

**Thread: Monitor and Lock real example<br/>**
https://www.programcreek.com/2011/12/monitors-java-synchronization-mechanism/

_**java.util.concurrent.lock**_ : https://www.journaldev.com/2377/java-lock-example-reentrantlock

http://www.codejava.net/java-core/concurrency/java-readwritelock-and-reentrantreadwritelock-example

https://www.concretepage.com/java/example_readwriteLock_java

https://www.concretepage.com/java/reentrantlock-java-example-with-lock-unlock-trylock-lockinterruptibly-isheldbycurrentthread-and-getholdcount

_**Thread Pool**_: Thread Pools are useful when you need to limit the number of threads running in your application at the same time. There is a performance overhead associated with starting a new thread, and each thread is also allocated some memory for its stack etc.

Instead of starting a new thread for every task to execute concurrently, the task can be passed to a thread pool. As soon as the pool has any idle threads the task is assigned to one of them and executed. Internally the tasks are inserted into a _**Blocking Queue**_ which the threads in the pool are dequeuing from. When a new task is inserted into the queue one of the idle threads will dequeue it successfully and execute it. The rest of the idle threads in the pool will be blocked waiting to dequeue tasks.

Java 5 comes with built in thread pools in the _**java.util.concurrent**_ package, so you don't have to implement your own thread pool.

http://www.baeldung.com/thread-pool-java-and-guava

http://tutorials.jenkov.com/java-util-concurrent/executorservice.html

_**Executor Framework**_ best explained: http://mrbool.com/working-with-java-executor-framework-in-multithreaded-application/27560

https://stackabuse.com/concurrency-in-java-the-executor-framework/

https://www.geeksforgeeks.org/thread-pools-java/

http://www.codejava.net/java-core/concurrency/java-concurrency-understanding-thread-pool-and-executors

_**Use of fairness flag in Reentrant Lock**_: https://mishrabagish.wordpress.com/2012/12/17/explicit-vs-intrinsic-locks-in-java-ensuring-thread-scheduling-fairness/

If a thread is trying to acquire a lock already owned by some other thread then it is guaranteed to fail but if the owning thread is trying to acquire the same lock once again, its internal hold count will be incremented by one.

_**Monitor**_ : A monitor is an instance of a class that can be used safely by several threads. All the methods of a monitor are executed with mutual exclusion. So at most one thread can execute a method of the monitor at the same time.

There is several advantages on using monitors instead of a lower-level mechanisms :

All the synchronization code is centralized in one location and the users of this code don’t need to know how it’s implemented.
* The code doesn't depend on the number of processes, it works for as many processes as you want
* You don’t need to release something like a mutex, so you cannot forget to do it

_**AtomicInteger**_ : https://examples.javacodegeeks.com/core-java/util/concurrent/atomic/atomicinteger/java-atomicinteger-example/

The AtomicReference class provides an object reference variable which can be read and written atomically. By atomic is meant that multiple threads attempting to change the same AtomicReference (e.g. with a compare-and-swap operation) will not make the AtomicReference end up in an inconsistent state. 

_**How to avoid deadlock:**_ One of the best ways to prevent the potential for deadlock is to avoid acquiring more than one lock at a time, which is often practical. However, if that is not possible, you need a strategy that ensures you acquire multiple locks in a consistent, defined order.

https://howtodoinjava.com/core-java/multi-threading/writing-a-deadlock-and-resolving-in-java/

_**Thread Interruption**_: If any thread is in sleeping or waiting state then using _**interrupt()**_ method, we can interrupt the execution of that thread by showing _**InterruptedException**_. A thread which is in the sleeping or waiting state can be interrupted with the help of interrupt() method of Thread class.

_**Reference**_: https://www.geeksforgeeks.org/how-a-thread-can-interrupt-an-another-thread-in-java/

_**CountDawnLatch and Cyclic barrier**_ : http://javarevisited.blogspot.in/2012/07/countdownlatch-example-in-java.html?m=1

http://www.java67.com/2015/06/how-to-use-cyclicbarrier-in-java.html

http://javarevisited.blogspot.in/2012/07/countdownlatch-example-in-java.html

**Cyclic Barrier** : https://www.netjstech.com/2016/01/cyclicbarrier-in-java-concurrency.html 

_**Callable and Future**_: https://www.geeksforgeeks.org/callable-future-java/

https://www.baeldung.com/java-runnable-callable

https://www.journaldev.com/1090/java-callable-future-example/amp

_**ThreadLocal**_: http://tutorials.jenkov.com/java-concurrency/threadlocal.html