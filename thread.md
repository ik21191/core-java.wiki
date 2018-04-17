_**Thread**_: A program can be divided into a number of small processes. Each small process can be addressed as a single thread (a lightweight process). You can think of a lightweight process as a virtual CPU that executes code or system calls. You usually do not need to concern yourself with lightweight processes to program with threads. Multithreaded programs contain two or more threads that can run concurrently and each thread defines a separate path of execution. This means that a single program can perform two or more tasks simultaneously. For example, one thread is writing content on a file at the same time another **thread** is performing spelling check.

In Java, the word thread means two different things.

An instance of **Thread** class.
or, A thread of execution.
An instance of **Thread** class is just an object, like any other object in java. But a thread of execution means an individual "lightweight" process that has its own call stack. In java each thread has its own call stack.

![thread-call-stack](https://github.com/ik21191/core-java/blob/master/staticFiles/thread-call-stack.jpg)

_**Thread Communication**_
<br/>Reference : https://www.studytonight.com/java/interthread-communication

**Thread: Monitor and Lock real example<br/>**
https://www.programcreek.com/2011/12/monitors-java-synchronization-mechanism/

http://www.javacreed.com/understanding-threads-monitors-and-locks/

_**java.util.concurrent.lock**_ : https://www.journaldev.com/2377/java-lock-example-reentrantlock

http://www.codejava.net/java-core/concurrency/java-readwritelock-and-reentrantreadwritelock-example

https://www.concretepage.com/java/example_readwriteLock_java

https://www.concretepage.com/java/reentrantlock-java-example-with-lock-unlock-trylock-lockinterruptibly-isheldbycurrentthread-and-getholdcount

_**Thread Pool**_: https://www.geeksforgeeks.org/thread-pools-java/