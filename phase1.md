# 1. Phase: Threads
Stock Nachos has an incomplete thread system. In this assignment, your job is to complete it, and then use it to solve several synchronization problems.

The first step is to read and understand the partial thread system we have written for you. This thread system implements thread fork, thread completion, and semaphores for synchronization. It also provides locks and condition variables built on top of semaphores.

After successful project setup, run Nachos `Machine.main()` method with `nachos.conf` configuration file available in project home directory. This causes methods of `ThreadedKernel` to be called in the order listed in the `Machine.main()` method:
```java
/**
 * Nachos main entry point.
 *
 * @param args the command line arguments.
 */
public static void main(final String[] args) {
    init(args);
    autoGrader = Lib.constructObject("AutoGrader", AutoGrader.class);

    new TCB().start(new Runnable() {
        public void run() {
            kernel = Lib.constructObject("Kernel.kernel", Kernel.class);
            autoGrader.init(privilege);
            kernel.initialize(args);

            kernel.selfTest();
            kernel.run();
            kernel.terminate();
        }
    });
}
```
1. For first phase the `ThreadedKernel` constructor is invoked to create the Nachos kernel (using special method to create Kernel instance based on the configuration file).
2. This kernel is initialized with `Kernel.initialize()`.
3. Kernel is "tested" with `Kernel.selfTest()` - this method can be place where you put your initial attempts to create some Nachos threads and try to write some synchronized code. Later on, to test your implementation more thoroughly, we suggest, that you use unit tests.
4. This kernel is finally run with `Kernel.run()`. For `ThreadedKernel` this method does nothing, since our kernel is not yet able to run user programs.

You should go ahead and try to trace execution path using debugger. If you have little experience with using java debugger, it's about time to get to know it very well. It will be great help implementing phases of Nachos. When you trace the execution path, it is helpful to keep track of the state of each thread and which procedures are on each thread's execution stack. You will notice that when one thread calls `TCB.contextSwitch()`, that thread stops executing, and another thread starts running. The first thing the new thread does is to return from `TCB.contextSwitch()`. This fact may see cryptic for you at this point, but you will understand threads once you understand why the `TCB.contextSwitch()` that gets called is different from the `TCB.contextSwitch()` that returns.

Properly synchronized code should work no matter what order the scheduler chooses to run the threads on the ready list. In other words, we should be able to put a call to `KThread.yield()` (causing the scheduler to choose another thread to run) anywhere in your code where interrupts are enabled, and your code should still be correct. You will be asked to write properly synchronized code as part of the later assignments, so understanding how to do this is crucial to being able to do the project.

----------

## 1. Task: Implement `KThread.join()`
Implement join on thread operation. When called on instance of a thread (this thread), current thread stops it's execution and waits for the thread (on which operation was called) to finish.

> Operation `join()` is a synchronization method that blocks the calling thread (that is, the thread that calls the method) until the thread whose `join()` method is called has completed. Use this method to ensure that a thread has been terminated. The caller will block indefinitely if the thread does not terminate.

#### Correctness constraints:
 - This thread must not be current thread.
 - If this thread is already finished returns immediately.
 - Before thread finishes, `join()` may be called only once on the thread.
 - The result of calling `join()` a second time on the same thread before it finishes is undefined, even if the second caller is a different thread than the first caller.

#### Test cases:
 - Test calling join on thread.
 - Test calling join on thread before thread has been started.
 - Test calling join on current thread.
 - Test calling join on finished thread.
 - Test calling join twice on the same thread from two different threads before the thread finishes.

----------

## 2. Task: Implement condition variables without using semaphores.
We have provided a sample implementation that uses semaphores. Your job is to provide an equivalent implementation without directly using semaphores (you may of course still use locks, even though they indirectly use semaphores). Once you are done, you will have two alternative implementations that provide the exact same functionality. Your second implementation of condition variables must reside in class `Condition2`.

> Condition variables are synchronization primitives that enable threads to wait until a particular condition occurs. Condition variables are user-mode objects that cannot be shared across processes. Condition variables enable threads to atomically release a lock and enter the sleeping state.

> In Nachos, condition variables are summed to obey **Mesa-style semantics**. When a `wake()` or `wakeAll()` wakes up another thread, the woken thread is simply put on the ready list, and it is the responsibility of the woken thread to reacquire the lock (this reacquire is taken core of in `sleep()`).

> By contrast, some implementations of condition variables obey **Hoare-style semantics**, where the thread that calls `wake()` gives up the lock and the CPU to the woken thread, which runs immediately and gives the lock and CPU back to the waker when the woken thread exits the critical section.

> The consequence of using Mesa-style semantics is that some other thread can acquire the lock and change data structures, before the woken thread gets a chance to run. The advance to Mesa-style semantics is that it is a lot easier to implement.

#### Correctness constraints:
 - Every condition variable is associated with some lock.
 - Multiple condition variables may be associated with the same lock.
 - Provides three operations:
   - `sleep()` - atomically release the lock and relinquish the CPU until woken, then reacquire the lock.
   - `wake()` - wake up a single thread sleeping in this condition variable, if possible.
   - `wakeAll()` - wake up all threads sleeping in this condition variable.
 - All three condition variable operations can only be used while holding the associated lock.

#### Test cases:
 - Tests if condition variable implementation works by using condition variable to synchronize incrementation and decrementation of single counter instance using multiple threads.
 - Tests if calling `wakeAll()` correctly wakes up all threads sleeping on condition variable.

----------

## Task 3: Remake Alarm class implementation without using busy waiting
Remake the Alarm class, by changing the `waitFor()` and `timerInterrupt()` methods implementations. A thread calls `waitFor(long x)` to suspend it's own execution until time has advanced to at least `now + x`. 

This is useful for threads that operate in real-time, for example, for blinking the cursor once per second. There is no requirement that threads start running immediately after waking up. You can just put them on the ready queue in `timerInterrupt()` after they have waited for at least the right amount of time. 

Do not fork any additional threads to implement `waitFor()`. You need only modify `waitFor()` and the timer interrupt handler `timerInterrupt()`. Call to `waitFor()` is not limited to one thread. Any number of threads may call it and be suspended at any one time.

#### Correctness constraints:
 - There must be no busy waiting in `waitFor()` method implementation.
 - Given `x` is number of ticks to wait, thread must suspend it's own execution until time has advanced to at least `now + x` ticks.
 - There can (and will) be multiple threads waiting for same timer interrupt to occur. Timer must correctly wake up all threads waiting for that interrupt.

#### Test cases:
 - Tests if alarm is working by repeatedly putting thread to sleep and storing machine times before thread goes to sleep and after thread awakes. After that it checks whether thread slept for expected number of ticks.
 - Tests if alarm correctly wakes all threads at the same time planned to wake up at the same time (at the same timer interrupt)

----------

## Task 4: Implement synchronous send and receive of one word messages
Implement synchronous send and receive of one word messages (also known as Ada-style rendezvous), using condition variables (don't use semaphores!). Implement the `Communicator` class with operations, `void speak(int word)` and `int listen()`.

Your solution should work even if there are multiple speakers and listeners for the same communicator (note: this is equivalent to a zero-length bounded buffer; since the buffer has no room, the producer and consumer must interact directly, requiring that they wait for one another). Each communicator should only use exactly one lock. If you're using more than one lock, you're making things too complicated.

#### Correctness constraints:
 - `speak()` atomically waits until `listen()` is called on the same `Communicator` object, and then transfers the word over to `listen()`. Once the transfer is made, both can return.
 - `listen()` waits until `speak()` is called, at which point the transfer is made and both can return (`listen()` returns the word). 

#### Test cases:
 - Does simple test with one speaker and one listener thread. Speaker sends one message to listener using communicator instance.
 - Tests sending multiple messages through communicator using multiple speakers and multiple listeners.
