## Task 5: Implement priority scheduling in Nachos
Implement priority scheduling in Nachos by completing the `PriorityScheduler` class. Priority scheduling is a key building block in real-time systems. Note that in order to use your priority scheduler, you will need to change a line in **`nachos.conf`** that specifies the scheduler class to use. The `ThreadedKernel.scheduler` key is initially equal to `RoundRobinScheduler`. You need to change this to `PriorityScheduler` when you're ready to run Nachos with priority scheduling.

> **A round-robin scheduler** tracks waiting threads in FIFO queues, implemented with linked lists. When a thread begins waiting for access, it is appended to the end of a list. The next thread to receive access is always the first thread in the list. This causes access to be given on a first-come first-serve basis.

Note that all scheduler classes extend the abstract class `Scheduler`. You must implement the methods `getPriority()`, `getEffectivePriority()`, `setPriority()`, `increasePriority()` and `decreasePriority()`.

> **A priority scheduler** associates a priority with each thread. The next thread to be dequeued is always a thread with priority no less than any other waiting thread's priority. Like a round-robin scheduler, the thread that is dequeued is, among all the threads of the same (highest) priority, the thread that has been waiting longest.

> Essentially, a priority scheduler gives access in a round-robin fashion to all the highest-priority threads, and ignores all other threads. This has the potential to starve a thread if there's always a thread waiting with higher priority.

An issue with priority scheduling is priority inversion. If a high priority thread needs to wait for a low priority thread (for instance, for a lock held by a low priority thread), and another high priority thread is on the ready list, then the high priority thread will never get the CPU because the low priority thread will not get any CPU time. A partial fix for this problem is to have the waiting thread donate its priority to the low priority thread while it is holding the lock.

Implement the priority scheduler so that it donates priority, where possible. Be sure to implement `Scheduler.getEffectivePriority()`, which returns the priority of a thread after taking into account all the donations it is receiving.

Note that while solving the priority donation problem, you will find a point where you can easily calculate the effective priority for a thread, but this calculation takes a long time. You need to speed this up by caching the effective priority and only recalculating a thread's effective priority when it is possible for it to change.

It is important that you do not break the abstraction barriers while doing this part -- the Lock class does not need to be modified. Priority donation should be accomplished by creating a subclass of `ThreadQueue` that will accomplish priority donation when used with the existing `Lock` class, and still work correctly when used with the existing `Semaphore` and `Condition` classes.

### Correctness constraints:
 - The next thread to be dequeued is always a thread with priority no less than any other waiting thread’s priority.
 - The thread that is dequeued is, among all the threads of the same (highest) priority, the thread that has been waiting longest.
 - To partially solve priority inversion problem implement priority donation. Donate priority from higher priority thread to thread with lower priority, if lower priority thread holds some resource (e. g. lock), that higher priority thread has interest in.
 - Minimize need for effective priority recalculations, as it is expensive to compute. Implement effective priority caching.

### Test cases:
 - _**Tests priority scheduling without priority donation:**_ Creates multiple threads with random priority, which is higher than main thread priority. Yields from main thread and after main thread gets scheduled again expects, that all other threads have finished their execution. Also checks that their schedule order was correct.
 - _**Tests priority scheduling without priority donation while altering priorities:**_ Creates two threads. First with higher initial priority and second with lower initial priority. After thread with higher initial priority gets scheduled, it decreases it's priority to be lower than second thread and yields. Expects that second thread (with lower initial priority) ends before first thread.
 - _**Tests priority scheduling with priority donation:**_ Tests if priority donation works in priority scheduler implementation. Creates two threads. First with higher priority and second with lower priority (but still higher than main thread). Main thread with lowest priority of all acquires the lock before yielding. After highest priority thread will be scheduled, it should go to sleep on lock because the lock is held by main thread. Next scheduled thread should be main thread even though it has lower priority, because of priority donation. At the end expects correct finishing order of threads.
 - _**Tests transitive priority donation while altering priorities:**_ Tests if transitive priority donation works by creating two threads and together with main thread and in assistance of two locks effectively reverses order in which threads will finish their execution parts.