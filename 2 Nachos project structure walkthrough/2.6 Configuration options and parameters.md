# Configuration options and parameters
Nachos can be passed several command line arguments when starting. Besides these arguments you must use nachos configuration file. Configuration file ends with _.conf_ extension and resides in resources directory of the project.

## Command Line Arguments
You can also display this summary of command line arguments by running Nachos with **_-h_** argument.

 - **_-d < debug flags >_**
	 - Enable some debug flags, e.g. **_-d ti_**. Available debug flags:
		 - **_c_** : COFF loader info
		 - **_e_** : ELF loader info
		 - **_i_** : HW interrupt controller info
		 - **_p_** : processor info
		 - **_m_** : disassembly
		 - **_M_** : more disassembly
		 - **_t_** : thread info
		 - **_a_** : process info (formerly "address space", hence a)
		 - **_s_** : security manager info
		 - **_n_** : net info
		 - **_v_** : VM kernel info
 - **_-h_**
	 - Print this help message.
 - **_-m < number of pages >_**
	 - Specify the number of pages of physical memory, instead of the value of the configuration variable **_Processor.numPhysPages_**.
 - **_-s < seed >_**
	 - Specify the seed for the random number generator.
 - **_-x < program >_**
	 - Specify a program that `UserKernel.run()` should execute, instead of the value of the configuration variable **_Kernel.shellProgram_**.
 - **_-z_**
	 - Print the copyright message.
 - **_-[] < config file >_**
	 - Specify a config file to use, instead of the default _nachos.conf_.

## Nachos configuration file
When Nachos starts, it reads in _nachos.conf_ (by default) from the project resources directory.  It contains a bunch of keys and values, in the simple format "key = value" with one key/value pair per line. To change the default scheduler, default shell program, to change the amount of memory the simulator provides, or to reduce network reliability, modify this file.

 - **_Machine.stubFileSystem_** -- Specifies whether the machine should provide a stub file system. A stub file system just provides direct access to the test directory. Since we're not doing the file system project, this should always be _true_.

 - **_Machine.processor_** -- Specifies whether the machine should provide a MIPS processor. In the first project, we only run kernel code, so this is _false_. In the other projects it should be _true_.

 - **_Machine.console_** -- Specifies whether the machine should provide a console. Again, the first project doesn't need it, but the rest of them do.

 - **_Machine.disk_** -- Specifies whether the machine should provide a simulated disk. No file system project, so this should always be false.

 - **_Processor.usingTLB_** -- Specifies whether the MIPS processor provides a page table interface or a TLB interface. In page table mode (phase 2), the processor accesses an arbitrarily large kernel data structure to do address translation. In TLB mode (phases 3 and 4), the processor maintains a small TLB (4 entries).

 - **_Processor.numPhysPages_** -- The number of pages of physical memory.  Each page is 1K. This is normally 64, but we can lower it in phase 3 to see whether projects thrash or crash.

 - **_NachosRuntimeRecorder.recordSyscalls_** -- The flag to indicate, if syscalls should be recorded. If this is set to _true_, each syscall data (type, parameters, return value etc.) will be stored in `NachosRuntimeRecorder`. These records are used when evaluating correctness of the tests in the phase 2. Normally it is set to _false_. When set to _true_, it can cause some undesirable excessive memory usage, e.g. when running shell emulator _sh.elf_, which calls **`read`**  syscall in infinite loop.

 - **_NetworkLink.reliability_** -- The number between 0.0 and 1.0, representing reliability of the network used when randomly dropping packets in `NetworkLink.sendInterrupt()`. Relevant only in phase 4.

 - **_ThreadedKernel.scheduler_** -- The canonical class name of the scheduler to use. It must be a sub-class of the abstract base class `Scheduler`. Scheduler is responsible for scheduling threads for all limited resources, be it the CPU, a synchronization construct like a lock or a semaphore.

 - **_Kernel.shellProgram_** -- Specifies a program that `UserKernel.run()` should execute. This program must be inside the nachos home directory. For example _halt.elf_ or _sh.elf_.

 - **_Kernel.processClassName_** -- The canonical class name of the process instance that will be created when `UserProcess.newUserProcess()` is called. Varies depending on the phase. For phase 2, this should be `nachos.userprog.UserProcess`, for phase 3 this holds `nachos.vm.VMProcess` and for phase 4 it is `nachos.network.NetProcess`.

 - **_Kernel.kernel_** -- Specifies what kernel class (using canonical name) to dynamically load.  For phase 1, this is `nachos.threads.ThreadedKernel`. For phase 2, this should be `nachos.userprog.UserKernel`. For phase 3, `nachos.vm.VMKernel`. For phase 4, `nachos.network.NetKernel`.
