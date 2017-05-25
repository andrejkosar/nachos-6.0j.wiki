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