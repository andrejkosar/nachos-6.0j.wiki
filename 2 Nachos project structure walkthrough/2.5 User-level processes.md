# User-Level Processes
Nachos runs each user program in its own private address space. Nachos can run any ELF (Executable and Linkable Format) or COFF (Common Object File Format) MIPS binaries that meet a few restrictions. Most notably, the code must only make system calls that Nachos understands. Also, the code must not use any floating point instructions, because the Nachos MIPS simulator does not support coprocessors.

Support for ELF binary in Nachos is another functionality added to modernize Nachos. GCC has discontinued support for _mips-coff_ platforms like _"mips-\*-ultrix\*"_, so if you want use it you will need to use an old version of binutils (2.23.2 is last version, that was tested and worked) and GCC (4.8.1 is last tested working version). By default Nachos currently supports executing ELF binaries, which is modern, current, common, standard format used on UNIX systems. As far as Nachos is concerned a lot of things are similar between ELF and COFF formats, so most of the following applies for both.

The COFF support was not entirely removed from nachos, it is just not used anymore. COFF Binary loader is there in `nachos.machine.coff` package for everyone, who is interested, to look at it, and compare it with ELF binary loader class inside of `nachos.machine.elf` package (It was modeled to be as much as possible similar to COFF loader).

## Loading ELF Binaries
ELF (Executable and Linkable Format) binaries contain a lot of information, but very little of it is actually relevant to Nachos programs. Further, Nachos provides a ELF loader class, `Elf`, that abstracts away most of the details. But a few details are still important.

An ELF binary consists of ELF header with fixed position in the beginning of the file (represented by `ElfHeader` class), one or more sections each with it's header (represented by `ElfSectionHeader` class), and optional program header table (rows represented by `ElfProgramHeader` class). A section is a contiguous chunk of virtual memory, all the bytes of which have similar attributes (code vs. data, read-only vs. read-write, initialized vs. uninitialized). When Nachos loads a program, it creates a new processor, and then copies each section into the program's virtual memory, at some start address specified by the section. An ELF binary also specifies an initial value for the PC register. The kernel must initialize this register, as well as the stack pointer, and then instruct the processor to start executing the program.

The `Elf` constructor takes one argument, an `OpenFile` referring to the MIPS binary file. If there is any error parsing the headers of the specified binary, an `ElfLoadingException` is thrown. Note that if this constructor succeeds, the file belongs to the `Elf` object, so it should not be closed or accessed anymore, except through `Elf` operations.

There are four `Elf` methods:

 - `getNumSections()` returns the number of sections in this binary.
 - `getSection()` takes a section number, between 0 and `getNumSections()` - 1, and returns a `ElfSectionHeader` object representing the section. This class is described below.
 - `getEntryPoint()` returns the value with which to initialize the program counter.
 - `close()` releases any resources allocated by the loader. This includes closing the file passed to the constructor.

The `ElfSectionHeader` class allows Nachos to access a single section within an ELF executable. Note that while the MIPS cross-compiler generates a variety of sections, the only important distinction to the Nachos kernel is that some sections are read-only (i.e. the program should never write to any byte in the section), while some sections are read-write (i.e. non-const data). There are five methods for accessing ELF sections:

 - `getFirstVPN()` returns the first virtual page number occupied by the section.
 - `getLength()` returns the number of pages occupied by the section. This section therefore occupies pages `getFirstVPN()` through `getFirstVPN()` + `getLength()` - 1. Sections should never overlap.
 - `isReadOnly()` returns true if and only if the section is read-only (i.e. it only contains code or constant data).
 - `loadPage()` reads a page of the section into main memory. It takes two arguments, the page within the section to load (in the range 0 through `getLength()` - 1) and the physical page of memory to write.
 - `isLoadable()` checks if section contains loadable flag. This method is used when loading ELF binary and checking if executable is not fragmented somehow (this is additional in comparison with COFF loader).

## Starting a Process
There are minor differences in starting first user process in comparison with starting another processes from that process. These differences were introduced along with support for better exception reporting back to the main Java thread. The first user process is started in somewhat synchronous manner inside of the method `UserProcess.syncExecute()`. It is synchronous, because main Java thread (created for us automatically when JVM starts) sleeps, until user process thread `UThread` finishes it's execution (or throws an exception). It is the last step of the method. Following happens before this step and applies for both `syncExecute()` and `asyncExecute()`. 

> **Caution:** `UserProcess.syncExecute()` should ever be used together with main `KThread` only, because it causes calling thread to go to sleep. Main thread is woken by the `UserKernel.terminate()` method, which in turn calls `NachosRuntimeRecorder.reportFinishingLastUserThread()`.

The kernel starts a process in two steps. First, it calls `UserProcess.newUserProcess()` to instantiate a process of the appropriate class. This is necessary because the process class changes as more functionality is added to each process. Second, it calls `syncExecute()` to load and execute the program, passing the name of the file containing the binary and an array of arguments.

`syncExecute()` in turn takes two steps. It first loads the program into the process's address space by calling `load()`. It then forks a new thread, which initializes the processor's registers and address translation information and then calls `Machine.processor().run()` to start executing user code.

`load()` opens the executable's file, instantiates an ELF loader to process it, verifies that the sections are contiguously placed in virtual memory, verifies that the arguments will fit within a single page, calculates the size of the program in pages (including the stack and arguments), calls `loadSections()` to actually load the contents of each section, and finally writes the command line arguments to virtual memory.

`load()` lays out the program in virtual memory as follows: first, starting at virtual address 0, the sections of the executable occupy a contiguous region of virtual memory. Next comes the stack, the size of which is determined by the variable `UserProcess.stackPages`. Finally, one page is reserved for command line arguments (that _argv_ array).

`loadSections()` allocates physical memory for the program and initializes its page table, and then loads sections to physical memory (though for the VM project, this loading is done lazily, delayed until pages are demanded). This is separated from the rest of `load()` because the loading mechanism depends on the details of the paging system.

In the code you are given, Nachos assumes that only a single process can exist at any given time. Therefore, `loadSections()` assumes that no one else is using physical memory, and it initializes its page table so as to map virtual memory addresses directly to physical memory addresses, without any translation (i.e. virtual address _n_ maps to physical address _n_).

The method `initRegisters()` zeros out the processor's registers, and then initializes the program counter, the stack pointer, and the two argument registers (which hold _argc_ and _argv_) with the values computed by `load()`. `initRegisters()` is called exactly once by the thread forked.

## User Threads
User threads (that is, kernel threads that will be used to run user code) require additional state. Specifically, whenever a user thread starts running, it must restore the processor's registers, and possibly restore some address translation information as well. Right before a context switch, a user thread needs to save the processor's registers.

To accomplish this, there is a new thread class, `UThread`, that extends `KThread`. It is necessary to know which process, if any, the current thread belongs to. Therefore each `UThread` is bound to a single process.

`UThread` overrides `saveState()` and `restoreState()` from `KThread` so as to save/restore the additional information. These methods deal only with the user register set, and then direct the current process to deal with process-level state (i.e. address translation information). This separation makes it possible to allow multiple threads to run within a single process.

## System Calls and Exception Handling
User programs invoke system calls by executing the MIPS syscall instruction, which causes the Nachos kernel exception handler to be invoked (with the cause register set to `Processor.exceptionSyscall`). The kernel must first tell the processor where the exception handler is by calling `Machine.processor(). setExceptionHandler()`.

The default Kernel exception handler, `UserKernel.exceptionHandler()`, reads the value of the processor's cause register, determines the current process, and invokes `handleException()` on the current process, passing the cause of the exception as an argument. Again, for a syscall, this value will be `Processor. exceptionSyscall`.

The syscall instruction indicates a system call is requested, but doesn't indicate which system call to perform. By convention, user programs place the value indicating the particular system call desired into MIPS register **_r2_** (the first return register, **_v0_**) before executing the syscall instruction. Arguments to the system call, when necessary, are passed in MIPS registers **_r4_** through **_r7_** (i.e. the argument registers, **_a0_** ... **_a3_**), following the standard C procedure call convention. Function return values, including system call return values, are expected to be in register **_r2_** (**_v0_**) on return.

> **Note:** When accessing user memory from within the exception handler (or within Nachos in general), user-level addresses cannot be referenced directly. Recall that user-level processes execute in their own private address spaces, which the kernel cannot reference directly. Use `writeVirtualMemory()`, `readVirtualMemory()` and `readVirtualMemoryString()` to make use of pointer arguments to syscalls.
