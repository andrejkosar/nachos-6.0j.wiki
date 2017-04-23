# Phase 2: Multiprogramming
The second phase of Nachos is to implement support for multiprogramming. As in the first assignment, we give you some of the code you need. Your job is to complete the system and enhance it. Up to now, all the code you have written for Nachos has been part of the operating system kernel. In a real operating system, the kernel not only uses its procedures internally, but allows user-level programs to access some of its routines via system calls.

The first step is to read and understand the part of the system we have written for you. The kernel files are in the `nachos.userprog` package, and there are a few additional machine simulation classes that get used (inside `nachos.machine` package):

 - `Processor` class simulates a MIPS processor.
 - `SerialConsole` simulates a serial console (for keyboard input and text output).
 - `FileSystem` is a file system interface. To access files, use the `FileSystem` returned by `Machine.stubFileSystem()`.
 - This file system accesses files in the nachos home directory (by default it's called _`nachos_home`_).

The new kernel classes for this assignment include:

 - `UserKernel` - a multiprogramming kernel.
 - `UserProcess` - a user process. Manages the address space, and loads a program into virtual memory.
 - `UThread` - a thread capable of executing user MIPS code.
 - `SynchConsole` - a synchronized console. Makes it possible to share the machine's serial console among multiple threads.

In this assignment we are giving you a simulated CPU that models a real CPU (a MIPS R3000 chip). By simulating the execution, we have complete control over how many instructions are executed at a time, how the address translation works, and how interrupts and exceptions (including system calls) are handled. Our simulator can run normal programs compiled from C to the MIPS instruction set. The only caveat is that floating point operations are not supported.

The code we provide can run a single user-level MIPS program at a time, and supports just one system call **`halt`**. All halt does is ask the operating system to shut the machine down. This test program is found in _`nachos_home/halt.c`_ and represents the simplest supported MIPS program.

We have provided several other example MIPS programs in the nachos home directory of the Nachos distribution. You can use these programs to test your implementation, or you can write new programs. Of course, you won't be able to run the programs which make use of features such as I/O until you implement the appropriate kernel support! That will be your task in this project.

The nachos home directory includes C source files (_`.c`_ files) and Nachos user program binaries (_`.coff`_ files). The binaries can be built while in the directory by running gmake.

To run the halt program, go to the nachos home directory and gmake. Then specify second phase configuration file (for example by adding `-[] filename.conf` run option) and run nachos with `-d ma`. Trace what happens as the user program gets loaded, runs and invokes a system call (the 'm' debug flag enables MIPS disassembly, and the 'a' debug flag prints process loading information).

In order to compile the test programs, you need a MIPS cross-compiler. 

There are multiple stages to building a Nachos-compatible MIPS binary (all of which are handled by the nachos home _`Makefile`_):

 1. Source files (_`*.c`_) are compiled into object files (_`*.o`_) by mips-gcc.
 2. Some of the object files are linked into _`libnachos.a`_, the Nachos standard library.
_`start.s`_ is preprocessed and assembled into _`start.o`_. This file contains the assembly-language code to initialize a process. It also provides the **system call "stub code"** which allows system calls to be invoked. This makes use of the special MIPS instruction `syscall` which traps to the Nachos kernel to invoke a system call.
 3. An object file is linked with _`libnachos.a`_ to produce a Nachos-compatible MIPS binary, which has the extension _`*.coff`_ (COFF stands for Common Object File Format and is an industry-standard binary format which the Nachos kernel understands.).
 4. Note that if you create a new test file (_`*.c`_), you will need to append your program name to the variable TARGETS in the Makefile inside nachos home directory.

You can run other test programs by running nachos with `-x` _`PROGNAME.coff`_ where _`PROGNAME.coff`_ is the name of the MIPS program binary in the nachos home directory. Or you can specify program name to be run inside configuration file by specifying value for `Kernel.shellProgram`. Feel free to write your own C test programs -- in fact, you will need to do so for testing your own code!

We have provided you the assembly code necessary to invoke system calls from user programs (see _`start.s`_. The `SYSCALLSTUB` macro generates assembly code for each syscall).

----------

## Task 1: Implement file system calls
Implement the file system calls: **`creat`**, **`open`**, **`read`**, **`write`**, **`close`** and **`unlink`**, documented in _`syscall.h`_. You will see the code for **`halt`** system call in `UserProcess.handleHalt()`. It is best for you to place your new system calls here too. Note that you are not implementing a file system, rather, you are simply giving user processes the ability to access a file system that we have implemented for you.

You will need to bullet-proof the Nachos kernel from user program errors. There should be nothing a user program can do to crash the operating system (with the exception of explicitly invoking the **`halt`** syscall). In other words, you must be sure that user programs do not pass bogus arguments to the kernel which causes the kernel to corrupt it's internal state or that of other processes. Also, you must take steps to ensure that if a user process does anything illegal -- such as attempting to access unmapped memory or jumping to a bad address -- that the process will be killed cleanly and its resources freed.

Since the memory addresses passed as arguments to the system calls are virtual addresses, you need to use `UserProcess.readVirtualMemory()` and `UserProcess.writeVirtualMemory()` to transfer memory between the user process and the kernel.

A stub file system interface to the UNIX file system is already provided for you. The interface is given by the class `FileSystem`. You can access the stub filesystem through the static field `ThreadedKernel.fileSystem`. This filesystem is capable of accessing the nachos home directory in your Nachos distribution, which is going to be useful when you want to support the **`exec`** system call. You do not need to implement any file system functionality. You should examine carefully the specifications for `FileSystem` and `StubFileSystem` in order to determine what functionality you should provide in your syscalls, and what is handled by the file system.

Do not implement any kind of file locking as this is the file system's responsibility. If `ThreadedKernel.fileSystem.open()` returns a non-null `OpenFile`, then the user process is allowed to access the given file. Otherwise, you should signal an error. Likewise, you do not need to worry about the details of what happens if multiple processes attempt to access the same file at once. The stub filesystem handles these details for you.

### Correctness constraints:
 - User processes store filenames and other string arguments as null-terminated strings in their virtual address space. The **maximum length** of strings passed as arguments to system calls is **256 bytes**.
 - When a system call wishes to indicate an **error condition** to the user, it should **return -1** (not throw an exception within the kernel!). Otherwise, the system call should **return the appropriate value** as documented in _`syscall.h`_.
 - When any process is started, its **file descriptors 0 and 1** must refer to **standard input and standard output**. Use `UserKernel.console.openForReading()` and `UserKernel.console.openForWriting()` to make this easier. A user process is allowed to close these descriptors, just like descriptors returned by `FileSystem.open()`.
 - Your implementation should support up to **16 concurrently open files per process**, including stdin and stdout. Each file that a process has opened should have a unique file descriptor associated with it. The file descriptor should be a non-negative integer that is simply used to index into a table of currently-open files by that process. Note that a given file descriptor can be reused if the file associated with it is closed, and that different processes can use the same file descriptor (i.e. integer) to refer to different files.

> A **file descriptor** is a small, non-negative integer that refers to a file on disk or to a stream (such as console input, console output, and network connections). A file descriptor can be passed to `read()` and `write()` to read/write the corresponding file/stream. A file descriptor can also be passed to `close()` to release the file descriptor and any associated resources.

#### Correctness constraints for **`creat`**:
 - Opens specified file creating it if it does not exist.
 - Can only be used to create files on disk. Will never return a file descriptor referring to a stream.
 - Returns -1 if there was an error when reading filename from the virtual memory of this process (call to `readVirtualMemoryString()` returned _null_).
 - Returns -1 if there isn't free file descriptor.
 - Returns -1 if file specified is registered for deletion. File is registered for deletion if before call to **`creat`** system call, call to **`unlink`** have been performed.
 - Returns -1 if `FileSystem.open()` did not successfully open specified file (_null_ was returned).
 - Returns file descriptor number on success.

#### Correctness constraints for **`open`**:
 - Opens specified file.
 - Can only be used to open files on disk. Will never return a file descriptor referring to a stream.
 - Returns -1 if there was an error when reading filename from the virtual memory of this process (call to `readVirtualMemoryString()` returned _null_ ).
 - Returns -1 if there isn't free file descriptor.
 - Returns -1 if file specified is registered for deletion. File is registered for deletion if before call to **`open`** system call, call to **`unlink`** have been performed.
 - Returns -1 if `FileSystem.open()` did not successfully open specified file (_null_ was returned).
 - Returns file descriptor number on success.

#### Correctness constraints for **`read`**:
 - Reads up to specified count of bytes into buffer from the file referred to by file descriptor.
 - Returns -1 if provided file descriptor is out of range defined by number of concurrently open files per process, which is 16 including stdin and stdout.
 - Returns -1 if file present on specified file descriptor has undefined file position (caused by some error when calling **`read`** or **`write`** system calls on specified file).
 - Returns -1 if no open file is present on specified file descriptor.
 - On any error new file position is undefined, meaning file on specified file descriptor cannot be used for further reading or writing anymore. It can be closed and reopened however, although loss of data is present.
 - Returns number of bytes read on success. It is not necessarily an error if this number is smaller than the number of bytes requested. If the file descriptor refers to a file on disk, this indicates that the end of the file has been reached. If the file descriptor refers to a stream, this indicates that the fewer bytes are actually available right now than were requested, but more bytes may become available in the future.

#### Correctness constraints for **`write`**:
 - Writes up to specified count of bytes from buffer into the file referred to by file descriptor.
 - Returns -1 if provided file descriptor is out of range defined by number of concurrently open files per process, which is 16 including stdin and stdout.
 - Returns -1 if file present on specified file descriptor has undefined file position (caused by some error when calling **`read`** or **`write`** system calls on specified file).
 - Returns -1 if no open file is present on specified file descriptor.
 - Returns -1 if number of bytes written is smaller than the number of bytes requested. For disk files, this indicates that the disk is full. For streams, this indicates the stream was terminated by the remote host before all the data was transferred.
 - On any error new file position is undefined, meaning file on specified file descriptor cannot be used for further reading or writing anymore. It can be closed and reopened however, although loss of data is present.
 - Returns number of bytes written on success (zero indicates nothing was written).

#### Correctness constraints for **`close`**:
 - Closes a file descriptor, so that it no longer refers to any file or stream and may be reused.
 - Returns -1 if provided file descriptor is out of range defined by number of concurrently open files per process, which is 16 including stdin and stdout.
 - Returns -1 if no open file is present on specified file descriptor.
 - The resources associated with the file descriptor are released.
 - If the descriptor is the last reference to a disk file which has been removed using **`unlink`**, the file is deleted. If any error occured during file deletion returns -1;
 - Returns 0 on success.

#### Correctness constraints for **`unlink`**:
 - Deletes a file from the file system.
 - Returns -1 if there was an error when reading filename from the virtual memory of this process (call to `readVirtualMemoryString()` returned _null_ ).
 - If no processes have the file open, the file is deleted immediately and the space it was using is made available for reuse.
 - If any processes still have the file open, the file will remain in existence until the last file descriptor referring to it is closed.However, **`creat`** and **`open`** will not be able to return new file descriptors for the file until it is deleted.
 - Returns 0 on success.

### Test cases:
Some of the test cases implemented for this task depend on another system calls, which means, that they can fail even if test targeted system call implementation is correct. This coupling is caused by mutual dependency of the system calls (e. g. you cannot test if **`close`** works correctly, if you do not actually open file using **`open`** and get file descriptor by calling it).

#### Test cases for **`creat`**:
 - Tests if calling **`creat`** on absent file actually creates specified file.
 - Tests if calling **`creat`** on existing file opens file as expected.
 - Tests if calling **`creat`** returns -1 when provided file name exceeds max string length (256), because `readVirtualMemoryString()` is expected to return _null_.
 - Tests if **`creat`** returns -1 when no free file descriptor exists.
 - Tests if **`creat`** returns -1 when called on file registered for deletion.
 - Tests if **`creat`** returns -1 when `StubFileSystem` open files count (16) exceeds.

#### Test cases for **`open`**:
 - Tests if calling **`open`** on existing file opens file as expected.
 - Tests if calling **`open`** returns -1 when provided file name exceeds max string length (256), because `readVirtualMemoryString()` is expected to return _null_.
 - Tests if calling **`open`** on absent file returns -1.
 - Tests if **`open`** returns -1 when no free file descriptor exists.
 - Tests if **`open`** returns -1 when called on file register for deletion.
 - Tests if **`open`** returns -1 when `StubFileSystem` open files count (16) exceeds.

#### Test cases for **`read`**:
 - Tests if calling **`read`** on existing file returns expected file contents with expected length.
 - Tests if calling **`read`** on existing file with count of bytes larger than actual file contents returns expected file contents with expected actual length.
 - Tests if calling **`read`** returns -1 when provided file descriptor is out of range defined by number of concurrently open files per process, which is 16 including stdin and stdout.
 - Tests if calling **`read`** returns -1 when provided file descriptor has file position undefined.
 - Tests if calling **`read`** returns -1 when provided file descriptor has no open file present.
 - Tests if calling **`read`** on standard input file descriptor does not return -1.

#### Test cases for **`write`**:
 - Tests if calling **`write`** on existing file writes provided bytes into file as expected.
 - Tests if calling **`write`** returns -1 when provided file descriptor is out of range defined by number of concurrently open files per process, which is 16 including stdin and stdout.
 - Tests if calling **`write`** returns -1 when provided file descriptor has file position undefined.
 - Tests if calling **`write`** returns -1 when provided file descriptor has no open file present.
 - Tests if calling **`write`** successfully writes specified bytes into standard output.

#### Test cases for **`close`**:
 - Tests if calling **`close`** successfully closes opened file without modifying it.
 - Tests if calling **`close`** deletes file, which has been previously marked for deletion and is not opened by other process than current process.
 - Tests if calling **`close`** does not delete file, which has been previously marked for deletion, but still is opened by process other than current process.
 - Tests if calling **`close`** returns -1 when provided file descriptor is out of range defined by number of concurrently open files per process, which is 16 including stdin and stdout.
 - Tests if calling **`close`** returns -1 when provided file descriptor has no open file present.
 - Tests if calling **`close`** on standard input file descriptor successfully closes standard input opened at file descriptor 0 for each process by default.
 - Tests if calling **`close`** on standard output file descriptor successfully closes standard output opened at file descriptor 1 for each process by default.

#### Test cases for **`unlink`**:
 - Tests if calling **`unlink`** immediately deletes provided file, if the file is not opened by some process.
 - Tests if calling **`unlink`** does not delete file immediately, if the file is opened by current process only.
 - Tests if calling **`unlink`** does not delete file immediately, if the file is opened by other than current process.
 - Tests if calling **`unlink`** returns -1 when provided file name exceeds max string length (256), because `readVirtualMemoryString()` is expected to return _null_.

----------

## Task 2: Implement support for multiprogramming
The code we have given you is restricted to running one user process at a time. Your job is to make it work for multiple user processes. 

Come up with a way of allocating the machine's physical memory so that different processes do not overlap in their memory usage. Note that the user programs do not make use of `malloc()` or `free()`, meaning that user programs effectively have no dynamic memory allocation needs (and therefore, no heap). What this means is that you know the complete memory needs of a process when it is created. You can allocate a fixed number of pages for the process's stack.

We suggest maintaining a global linked list (or queue will be sufficient also) of free physical pages (perhaps as part of the `UserKernel` class). Be sure to use synchronization where necessary when accessing this list. Your solution must make **efficient use of memory** by allocating pages for the new process wherever possible. This means that it is **not** acceptable to only allocate pages in a **contiguous block**. Your solution must be able to **make use of "gaps"** in the free memory pool.

You will need to modify methods of the `UserProcess` class. 

You should maintain the `pageTable` for each user process, which maps the user's virtual addresses to physical addresses. The `TranslationEntry` class represents a single virtual-to-physical page translation. 

Modify `UserProcess.loadSections()` so that it allocates the number of pages that it needs (that is, based on the size of the user program), using the allocation policy that you decided upon above. This method should also set up the `UserProcess.pageTable` structure for the process, so that the process is loaded into the correct physical memory pages. If the new user process cannot fit into physical memory, **`exec`** should return an error. The field `TranslationEntry.readOnly` should be set to _true_ if the page is coming from a COFF section which is marked as read-only. You can determine this using the method `CoffSection.isReadOnly()`. 

Modify `UserProcess.unloadSections()` to release any resources allocated in `UserProcess.loadSections()`.

Modify `UserProcess.readVirtualMemory()` and `UserProcess.writeVirtualMemory()`, which copy data between the kernel and the user's virtual address space, so that they work with multiple user processes. The physical memory of the MIPS machine is accessed through the method `Machine.processor().getMemory()`. The total number of physical pages is `Machine.processor().getNumPhysPages()`. Note that these methods should not throw exceptions when they fail. Instead, they must always return the number of bytes transferred (even if that number is zero).

Note that the user threads (see the `UThread` class) already save and restore user machine state, as well as process state, on context switches. So, you are not responsible for these details.

### Correctness constraints:
 - Number of pages allocated for the processe's stack should be equal to 8.
 - Your solution must make efficient use of memory by allocating pages for the new process wherever possible. Make use of “gaps” in the free memory pool. 
 - All of a process’s memory is freed on exit (whether it exits normally, via the syscall **`exit`**, or abnormally, due to an illegal operation).

----------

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

----------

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