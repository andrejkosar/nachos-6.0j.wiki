## Task 2: Implement condition variables without using semaphores.
We have provided a sample implementation that uses semaphores. Your job is to provide an equivalent implementation without directly using semaphores (you may of course still use locks, even though they indirectly use semaphores). Once you are done, you will have two alternative implementations that provide the exact same functionality. Your second implementation of condition variables must reside in class `Condition2`.

> Condition variables are synchronization primitives that enable threads to wait until a particular condition occurs. Condition variables are user-mode objects that cannot be shared across processes. Condition variables enable threads to atomically release a lock and enter the sleeping state.

> In Nachos, condition variables are summed to obey **Mesa-style semantics**. When a `wake()` or `wakeAll()` wakes up another thread, the woken thread is simply put on the ready list, and it is the responsibility of the woken thread to reacquire the lock (this reacquire is taken core of in `sleep()`).

> By contrast, some implementations of condition variables obey **Hoare-style semantics**, where the thread that calls `wake()` gives up the lock and the CPU to the woken thread, which runs immediately and gives the lock and CPU back to the waker when the woken thread exits the critical section.

> The consequence of using Mesa-style semantics is that some other thread can acquire the lock and change data structures, before the woken thread gets a chance to run. The advance to Mesa-style semantics is that it is a lot easier to implement.

### Correctness constraints:
 - Every condition variable is associated with some lock.
 - Multiple condition variables may be associated with the same lock.
 - Provides three operations:
   - `sleep()` - atomically release the lock and relinquish the CPU until woken, then reacquire the lock.
   - `wake()` - wake up a single thread sleeping in this condition variable, if possible.
   - `wakeAll()` - wake up all threads sleeping in this condition variable.
 - All three condition variable operations can only be used while holding the associated lock.

### Test cases:
 - Tests if condition variable implementation works by using condition variable to synchronize incrementation and decrementation of single counter instance using multiple threads.
 - Tests if calling `wakeAll()` correctly wakes up all threads sleeping on condition variable.