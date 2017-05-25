## Task 4: Implement synchronous send and receive of one word messages
Implement synchronous send and receive of one word messages (also known as Ada-style rendezvous), using condition variables (don't use semaphores!). Implement the `Communicator` class with operations, `void speak(int word)` and `int listen()`.

Your solution should work even if there are multiple speakers and listeners for the same communicator (note: this is equivalent to a zero-length bounded buffer; since the buffer has no room, the producer and consumer must interact directly, requiring that they wait for one another). Each communicator should only use exactly one lock. If you're using more than one lock, you're making things too complicated.

### Correctness constraints:
 - `speak()` atomically waits until `listen()` is called on the same `Communicator` object, and then transfers the word over to `listen()`. Once the transfer is made, both can return.
 - `listen()` waits until `speak()` is called, at which point the transfer is made and both can return (`listen()` returns the word). 

### Test cases:
 - Does simple test with one speaker and one listener thread. Speaker sends one message to listener using communicator instance.
 - Tests sending multiple messages through communicator using multiple speakers and multiple listeners.