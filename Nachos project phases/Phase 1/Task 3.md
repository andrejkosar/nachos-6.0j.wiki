## Task 3: Remake Alarm class implementation without using busy waiting
Remake the Alarm class, by changing the `waitFor()` and `timerInterrupt()` methods implementations. A thread calls `waitFor(long x)` to suspend it's own execution until time has advanced to at least `now + x`. 

This is useful for threads that operate in real-time, for example, for blinking the cursor once per second. There is no requirement that threads start running immediately after waking up. You can just put them on the ready queue in `timerInterrupt()` after they have waited for at least the right amount of time. 

Do not fork any additional threads to implement `waitFor()`. You need only modify `waitFor()` and the timer interrupt handler `timerInterrupt()`. Call to `waitFor()` is not limited to one thread. Any number of threads may call it and be suspended at any one time.

### Correctness constraints:
 - There must be no busy waiting in `waitFor()` method implementation.
 - Given `x` is number of ticks to wait, thread must suspend it's own execution until time has advanced to at least `now + x` ticks.
 - There can (and will) be multiple threads waiting for same timer interrupt to occur. Timer must correctly wake up all threads waiting for that interrupt.

### Test cases:
 - Tests if alarm is working by repeatedly putting thread to sleep and storing machine times before thread goes to sleep and after thread awakes. After that it checks whether thread slept for expected number of ticks.
 - Tests if alarm correctly wakes all threads at the same time planned to wake up at the same time (at the same timer interrupt)