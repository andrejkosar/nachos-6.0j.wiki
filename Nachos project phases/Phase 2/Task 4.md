## Task 4: Implement a lottery scheduler
Implement `LotteryScheduler` class. Note that this class extends `PriorityScheduler`, so you should be able to reuse most of the functionality of that class. The lottery scheduler should not be a large amount of additional code. The only major difference is the mechanism used to pick a thread from a queue. A lottery is held, instead of just picking the thread with the highest priority. Your lottery scheduler should implement priority donation. 

> **A lottery scheduler** associates a number of tickets with each thread. When a thread needs to be dequeued, a random lottery is held, among all the tickets of all the threads waiting to be dequeued. The thread that holds the winning ticket is chosen.

Note that since this is a lottery scheduler, priority inversion can't actually lead to starvation! However, your scheduler must do priority donation anyway.

In a lottery scheduler, instead of donating priority, waiting threads transfer tickets to threads they wait for. Unlike a standard priority scheduler, a waiting thread always adds its ticket count to the ticket count of the queue owner. That means that, the owner's ticket count **is the sum** of its own tickets and the tickets of all waiters, **not the max**. Be sure to implement this correctly.

Your solution should work even if there are billions of tickets in the system (i.e. do not keep an array containing an entry for every ticket).

When `LotteryScheduler.increasePriority()` is called, the number of tickets held by a process should be incremented by one. Similarly, for `LotteryScheduler.decreasePriority()`, the number should be decremented by one.

The total number of (real) tickets in the system is guaranteed not to exceed `Integer.MAX_VALUE`. The maximum individual priority is now also `Integer.MAX_VALUE`, rather than 7 (`PriorityScheduler.priorityMaximum`). If you wish, you may also assume that the minimum priority is increased to 1 (from 0).

### Correctness constraints:
 - The next thread to be dequeued is the thread that holds the winning ticket.
 - Similarly to priority scheduler you need to implement tickets donation. Donate tickets from all waiting threads to queue owner.
 - Minimize need for number of tickets held recalculations, as it is expensive to compute. Implement caching similar to priority scheduler.

### Test cases:
 - Tests if lottery scheduling implementation does not deadlock, when thread tickets amounts are equal.
 - Tests if lottery scheduling implementation does not deadlock, when thread tickets amounts are not equal.
 - Tests if lottery scheduler implementation works, when no tickets donation is needed using statistical algorithm.
 - Tests if lottery scheduler implementation works, when tickets donation is present using statistical algorithm.
 - Tests if lottery scheduler implementation works, when transitive tickets donation is present using statistical algorithm.