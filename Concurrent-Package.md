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

**Semaphore** : https://www.edureka.co/blog/semaphore-in-java/