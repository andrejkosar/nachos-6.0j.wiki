## Task 1: Implement `KThread.join()`
Implement join on thread operation. When called on instance of a thread (this thread), current thread stops it's execution and waits for the thread (on which operation was called) to finish.

> Operation `join()` is a synchronization method that blocks the calling thread (that is, the thread that calls the method) until the thread whose `join()` method is called has completed. Use this method to ensure that a thread has been terminated. The caller will block indefinitely if the thread does not terminate.

### Correctness constraints:
 - This thread must not be current thread.
 - If this thread is already finished returns immediately.
 - Before thread finishes, `join()` may be called only once on the thread.
 - The result of calling `join()` a second time on the same thread before it finishes is undefined, even if the second caller is a different thread than the first caller.

### Test cases:
 - Test calling join on thread.
 - Test calling join on thread before thread has been started.
 - Test calling join on current thread.
 - Test calling join on finished thread.
 - Test calling join twice on the same thread from two different threads before the thread finishes.