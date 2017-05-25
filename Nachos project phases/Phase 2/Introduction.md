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