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

## 1. Task: Implement `KThread.join()`
Implement join on thread operation. When called on instance of a thread (this thread), current thread stops it's execution and waits for the thread (on which operation was called) to finish.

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