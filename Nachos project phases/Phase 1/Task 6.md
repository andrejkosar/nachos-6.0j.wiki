## Task 6: Solve boat transportation synchronization problem
Now that you have all of these synchronization devices, use them to solve this problem. You will find condition variables to be the most useful synchronization method for this problem.

A number of Hawaiian adults and children are trying to get from Oahu to Molokai. Unfortunately, they have only one boat which can carry maximally two children or one adult (but not one child and one adult). The boat can be rowed back to Oahu, but it requires a pilot to do so.

Arrange a solution to transfer everyone from Oahu to Molokai. You may assume that there are at least two children. The method `Boat.begin()` should fork off a thread for each child or adult. Your mechanism cannot rely on knowing how many children or adults are present beforehand, although you are free to attempt to determine this among the threads (i.e. you can't pass the values to your threads, but you are free to have each thread increment a shared variable, if you wish).

To show that the trip is properly synchronized, make calls to the appropriate static methods from the `Boat` class every time someone crosses the channel. When a child pilots the boat from Oahu to Molokai, call `Boat.childRowToMolokai()`. When a child rides as a passenger from Oahu to Molokai, call `Boat.childRideToMolokai()`. Make sure that when a boat with two people on it crosses, the pilot calls the _`RowTo`_ method before the passenger calls the _`RideTo`_ method.

Your solution must have no busy waiting, and it must eventually end. Note that it is not necessary to terminate all the threads -- you can leave them blocked waiting for a condition variable. The threads representing the adults and children cannot have access to the numbers of threads that were created, but you will probably need to use these number in `Boat.begin()` in order to determine when all the adults and children are across and you can return.

The idea behind this task is to use independent threads to solve a problem. You are to program the logic that a child or an adult would follow if that person were in this situation. For example, it is reasonable to allow a person to see how many children or adults are on the same island they are on. A person could see whether the boat is at their island. A person can know which island they are on. All of this information may be stored with each individual thread or in shared variables. So a counter that holds the number of children on Oahu would be allowed, so long as only threads that represent people on Oahu could access it.

What is not allowed is a thread which executes a "top-down" strategy for the simulation. For example, you may not create threads for children and adults, then have a controller thread simply send commands to them through communicators. The threads must act as if they were individuals.

Information which is not possible in the real world is also not allowed. For example, a child on Molokai cannot magically see all of the people on Oahu. That child may remember the number of people that he or she has seen leaving, but the child may not view people on Oahu as if it were there (assume that the people do not have any technology other than a boat).

You will reach a point in your simulation where the adult and child threads believe that everyone is across on Molokai. At this point, you are allowed to do one-way communication from the threads to begin() in order to inform it that the simulation may be over. It may be possible, however, that your adult and child threads are incorrect. Your simulation must handle this case without requiring explicit or implicit communication from `Boat.begin()` to the threads.

### Correctness constraints:
 - Boat always requires pilot to be rowed.
 - Boat can carry maximally two children or one adult.
 - Boat can not carry one adult and one child.
 - Your mechanism cannot rely on knowing how many children or adults are present beforehand.
 - When a boat with two people on it crosses, the pilot calls the _`RowTo`_ method before the passenger calls the _`RideTo`_ method.
 - Your solution must have no busy waiting.
 - Your solution must eventually end.
 - The threads must act as if they were individuals. No controller thread or "top-down" strategy is allowed.
 - Information which is not possible in the real world is also not allowed.

### Test cases:
 - Tests implementation with 2 children and 0 adults. Expects successful ending and  that all counters have correct values.
 - Tests implementation with 2 children and 1 adult. Expects successful ending and  that all counters have correct values.
 - Tests implementation with 3 children and 3 adults. Expects successful ending and  that all counters have correct values.
 - Tests implementation with 57 children and 43 adults. Expects successful ending and  that all counters have correct values.
 - Tests implementation with 0 children and 5 adults. Expects that solution will deadlock.
 - Tests implementation with 1 child and 5 adults. Expects that solution will deadlock.