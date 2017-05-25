## Task 3: Implement multiprogramming system calls
Implement the multiprogramming system calls **`exec`**, **`join`** and **`exit`**, also documented in _`syscall.h`_. 

Again, all the addresses passed in registers to **`exec`** and **`join`** are virtual addresses. You should use `readVirtualMemory()` and `readVirtualMemoryString()` to transfer memory between the kernel and the user process.

Again, you must bullet-proof these syscalls. Note that the state of the child process is entirely private to this process. This means that the parent and child do not directly share memory or file descriptors. Note that two processes can of course open the same file, for example, all processes should have file descriptors 0 and 1 mapped to the system console, as described in first task of this phase.

Unlike `KThread.join()`, only a process's parent can **`join`** to it. For instance, if A executes B and B executes C, A is not allowed to join to C, but B is allowed to join to C.

System call **`join`** takes a process ID as an argument, used to uniquely identify the child process which the parent wishes to join with. The process ID should be a globally unique positive integer, assigned to each process when it is created (although for this phase of the project, the only use of the process ID is in join, for later project phases it is important that the process ID is unique across all running processes in the system). The easiest way of accomplishing this is to maintain a static counter which indicates the next process ID to assign. Since the process ID is an integer, then it may be possible for this value to overflow if there are many processes in the system. For this project you are not expected to deal with this case, that is, assume that the process ID counter will not overflow.

When a process calls **`exit`**, its thread should be terminated immediately, and the process should clean up any state associated with it (i.e. free up memory, close open files, etc). Perform the same cleanup if a process exits abnormally.

The last process to call **`exit`** should cause the machine to halt by calling `Kernel.kernel.terminate()` (note that only the root process should be allowed to invoke the **`halt`** system call, but the last exiting process should call `Kernel.kernel.terminate()` directly).

Besides implementing these system calls make sure, that **`halt`** system call can only be invoked by the "root" process -- that is, the first process in the system. If another process attempts to invoke **`halt`**, the system call should be ignored and return immediately.

### Correctness constraints:
 - Again user processes store filenames and other string arguments as null-terminated strings in their virtual address space. The **maximum length** of strings passed as arguments to system calls is **256 bytes**.
 - As in the first task when a system call wishes to indicate an **error condition** to the user, it should **return -1** (not throw an exception within the kernel!). Otherwise, the system call should **return the appropriate value** as documented in _`syscall.h`_.
 - State of the child process is entirely private to this process.

#### Correctness constraints for **`halt`**:
 - Halts the Nachos machine.
 - Only "root" process is allowed to successfully execute this syscall. Otherwise ignore the call to this system call.

#### Correctness constraints for **`exit`**:
 - Terminates the current process immediately.
 - Any open file descriptors belonging to the process are closed.
 - Any children of the process no longer have a parent process.
 - Frees all allocated memory associated with the process.
 - If this is last running process, it should cause machine to halt by calling `Kernel.kernel.terminate()`.
 - Call to **`exit`** should never return.

#### Correctness constraints for **`exec`**:
 - Executes the program stored in the specified file, with the specified arguments, in a new child process.
 - The child process has a new unique process ID, and starts with stdin opened as file descriptor 0, and stdout opened as file descriptor 1.
 - Returns -1 if there was an error when reading executable filename from the virtual memory of this process (call to `readVirtualMemoryString()` returned _null_ ).
 - Returns -1 if executable filename does not end with _`.coff`_ extension.
 - Parameter `argv` is an array of pointers to null-terminated strings that represent the arguments to pass to the child process. If there is any error during reading this arguments, -1 should be returned.
 - Returns -1 if there is any problem during start of the execution of the child process.
 - Returns child process's process ID on success, which can be used in **`join`**.

#### Correctness constraints for **`join`**:
 - Suspend execution of the current process until the child process specified by the process ID argument has exited.
 - Returns -1 if provided process ID doesn't exist.
 - Returns -1 if provided process ID refers to process that is not this process's child process.
 - If the child has already exited by the time of the call, returns immediately.
 - When the current process resumes, it disowns the child process, so that **`join`** cannot be used on that process again.
 - Returns 1 if the child exited normally.
 - Returns 0 if the child exited as a result of an unhandled exception.

### Test cases:
Similarly to tests in file system calls, some of the test cases implemented for this task depend on another system calls, which means, that they can fail even if test targeted system call implementation is correct. This coupling is again caused by mutual dependency of the system calls.

#### Test cases for **`halt`**:
 - Tests if calling **`halt`** actually stops nachos machine execution.
 - Tests if calling **`halt`** actually stops nachos machine execution and prevents any created child process to start it's execution.
 - Tests if calling **`halt`** does not stop nachos machine execution, if called by other than root process.

#### Test cases for **`exit`**:
 - Tests if calling **`exit`** terminates current process with specified exit status.
 - Tests if last call to **`exit`** terminates nachos machine.
 - Tests if calling **`exit`** deletes file marked for deletion, if the file is not opened by other process.
 - Tests if calling **`exit`** does not delete file marked for deletion, if the file still remains opened by some other process.

#### Test cases for **`exec`**:
 - Tests if calling **`exec`** successfully executes specified user program.
 - Tests if calling **`exec`** returns -1 when provided executable filename exceeds max string length (256), because `readVirtualMemoryString()` is expected to return _null_.
 - Tests if calling **`exec`** returns -1 when provided executable filename does not end with _.coff_ extension.
 - Tests if calling **`exec`** returns -1 when one of the arguments exceeds max string length (256).
 - Tests if calling **`exec`** returns -1 when provided executable file does not exist.

#### Test cases for **`join`**:
 - Tests if calling **`join`** suspends current process until child process finishes it's execution.
 - Tests if calling **`join`** returns -1 when provided process pid does not exist.
 - Tests if calling **`join`** returns -1 when provided child process pid does not belong to process, which is child process of the current process.
 - Tests if second call to **`join`** returns -1 when called on the same child for the second time.