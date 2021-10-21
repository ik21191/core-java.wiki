**Lock** 

<pre>
<code>
javap java.util.concurrent.locks.Lock
Compiled from "Lock.java"
public interface java.util.concurrent.locks.Lock {
  public abstract void lock();
  public abstract void lockInterruptibly() throws java.lang.InterruptedException;
  public abstract boolean tryLock();
  public abstract boolean tryLock(long, java.util.concurrent.TimeUnit) throws java.lang.InterruptedException;
  public abstract void unlock();
  public abstract java.util.concurrent.locks.Condition newCondition();
}
</code>
</pre>

**ReentrantLock** :

<pre>
<code>
public class java.util.concurrent.locks.ReentrantLock implements java.util.concurrent.locks.Lock,java.io.Serializable {
  public java.util.concurrent.locks.ReentrantLock();
  public java.util.concurrent.locks.ReentrantLock(boolean);
  public void lock();
  public void lockInterruptibly() throws java.lang.InterruptedException;
  public boolean tryLock();
  public boolean tryLock(long, java.util.concurrent.TimeUnit) throws java.lang.InterruptedException;
  public void unlock();
  public java.util.concurrent.locks.Condition newCondition();
  public int getHoldCount();
  public boolean isHeldByCurrentThread();
  public boolean isLocked();
  public final boolean isFair();
  protected java.lang.Thread getOwner();
  public final boolean hasQueuedThreads();
  public final boolean hasQueuedThread(java.lang.Thread);
  public final int getQueueLength();
  protected java.util.Collection<java.lang.Thread> getQueuedThreads();
  public boolean hasWaiters(java.util.concurrent.locks.Condition);
  public int getWaitQueueLength(java.util.concurrent.locks.Condition);
  protected java.util.Collection<java.lang.Thread> getWaitingThreads(java.util.concurrent.locks.Condition);
  public java.lang.String toString();
}

</code>
</pre>

_**java.util.concurrent.lock**_ : https://www.journaldev.com/2377/java-lock-example-reentrantlock

http://www.codejava.net/java-core/concurrency/java-readwritelock-and-reentrantreadwritelock-example

https://www.concretepage.com/java/example_readwriteLock_java

https://www.concretepage.com/java/reentrantlock-java-example-with-lock-unlock-trylock-lockinterruptibly-isheldbycurrentthread-and-getholdcount

## Thread Pool and Executor Framework:
**Why need thread pool:** https://medium.com/coding-becomes-easy/how-threadpool-works-internally-in-java-904f1e87fea <br/>
_**Thread Pool**_: Thread Pools are useful when you need to limit the number of threads running in your application at the same time. There is a performance overhead associated with starting a new thread, and each thread is also allocated some memory for its stack etc.

Instead of starting a new thread for every task to execute concurrently, the task can be passed to a thread pool. As soon as the pool has any idle threads the task is assigned to one of them and executed. Internally the tasks are inserted into a _**Blocking Queue**_ which the threads in the pool are dequeuing from. When a new task is inserted into the queue one of the idle threads will dequeue it successfully and execute it. The rest of the idle threads in the pool will be blocked waiting to dequeue tasks.

Java 5 comes with built in thread pools in the _**java.util.concurrent**_ package, so you don't have to implement your own thread pool.
<pre>
<code>
Compiled from "Executor.java"
public interface java.util.concurrent.Executor {
  public abstract void execute(java.lang.Runnable);
}
</code>
</pre>

<pre>
<code>
Compiled from "ExecutorService.java"
public interface java.util.concurrent.ExecutorService extends java.util.concurrent.Executor {
  public abstract void shutdown();
  public abstract java.util.List<java.lang.Runnable> shutdownNow();
  public abstract boolean isShutdown();
  public abstract boolean isTerminated();
  public abstract boolean awaitTermination(long, java.util.concurrent.TimeUnit) throws java.lang.InterruptedException;
  public abstract <T> java.util.concurrent.Future<T> submit(java.util.concurrent.Callable<T>);
  public abstract <T> java.util.concurrent.Future<T> submit(java.lang.Runnable, T);
  public abstract java.util.concurrent.Future<?> submit(java.lang.Runnable);
  public abstract <T> java.util.List<java.util.concurrent.Future<T>> invokeAll(java.util.Collection<? extends java.util.concurrent.Callable<T>>) throws java.lang.InterruptedException;
  public abstract <T> java.util.List<java.util.concurrent.Future<T>> invokeAll(java.util.Collection<? extends java.util.concurrent.Callable<T>>, long, java.util.concurrent.TimeUnit) throws java.lang.InterruptedException;
  public abstract <T> T invokeAny(java.util.Collection<? extends java.util.concurrent.Callable<T>>) throws java.lang.InterruptedException, java.util.concurrent.ExecutionException;
  public abstract <T> T invokeAny(java.util.Collection<? extends java.util.concurrent.Callable<T>>, long, java.util.concurrent.TimeUnit) throws java.lang.InterruptedException, java.util.concurrent.ExecutionException, java.util.concurrent.TimeoutException;
}
</code>
</pre>

http://www.baeldung.com/thread-pool-java-and-guava

http://tutorials.jenkov.com/java-util-concurrent/executorservice.html

_**Executor Framework best explained:**_  http://mrbool.com/working-with-java-executor-framework-in-multithreaded-application/27560

https://stackabuse.com/concurrency-in-java-the-executor-framework/

https://www.geeksforgeeks.org/thread-pools-java/

http://www.codejava.net/java-core/concurrency/java-concurrency-understanding-thread-pool-and-executors

https://www.baeldung.com/java-executor-service-tutorial

https://winterbe.com/posts/2015/04/07/java8-concurrency-tutorial-thread-executor-examples/<br/>
https://stackify.com/java-thread-pools/<br/>

_**Use of fairness flag in Reentrant Lock**_: https://mishrabagish.wordpress.com/2012/12/17/explicit-vs-intrinsic-locks-in-java-ensuring-thread-scheduling-fairness/

### Callable and Future:
https://www.geeksforgeeks.org/callable-future-java/

https://www.baeldung.com/java-runnable-callable

https://www.journaldev.com/1090/java-callable-future-example/amp

If a thread is trying to acquire a lock already owned by some other thread then it is guaranteed to fail but if the owning thread is trying to acquire the same lock once again, its internal hold count will be incremented by one.

_**Monitor**_ : A monitor is an instance of a class that can be used safely by several threads. All the methods of a monitor are executed with mutual exclusion. So at most one thread can execute a method of the monitor at the same time.

There is several advantages on using monitors instead of a lower-level mechanisms :

All the synchronization code is centralized in one location and the users of this code don’t need to know how it’s implemented.
* The code doesn't depend on the number of processes, it works for as many processes as you want
* You don’t need to release something like a mutex, so you cannot forget to do it

_**AtomicInteger**_ : https://examples.javacodegeeks.com/core-java/util/concurrent/atomic/atomicinteger/java-atomicinteger-example/

The AtomicReference class provides an object reference variable which can be read and written atomically. By atomic is meant that multiple threads attempting to change the same AtomicReference (e.g. with a compare-and-swap operation) will not make the AtomicReference end up in an inconsistent state. 

_**CountDawnLatch and Cyclic barrier**_ : http://javarevisited.blogspot.in/2012/07/countdownlatch-example-in-java.html?m=1

http://www.java67.com/2015/06/how-to-use-cyclicbarrier-in-java.html

http://javarevisited.blogspot.in/2012/07/countdownlatch-example-in-java.html

**Cyclic Barrier** : https://www.netjstech.com/2016/01/cyclicbarrier-in-java-concurrency.html 

**Semaphore** : https://techvidvan.com/tutorials/semaphore-in-java/

**BlockingQueue** : https://www.baeldung.com/java-blocking-queue