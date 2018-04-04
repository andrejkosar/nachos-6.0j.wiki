# Welcome to Nachos wikis
This is the Nachos wiki home page. There is plenty of information in Nachos wiki, that will definitely help you with understanding operating systems concepts and principles, and with implementing Nachos.

## Wiki contents
 - [Welcome to Nachos wikis]()
 - [1 Nachos project setup walkthrough](#wiki-contents)
	 - [1.1 Building MIPS cross-compiler](../1%20Nachos%20project%20setup%20walkthrough/1.1-Building-MIPS-cross-compiler)
	 - [1.2 Using Nachos in IntelliJ IDEA](../1%20Nachos%20project%20setup%20walkthrough/1.2-Using-Nachos-in-IntelliJ-IDEA)
 - [2 Nachos project structure walkthrough](#wiki-contents)
	 - [2.1 History and the Java port](../2%20Nachos%20project%20structure%20walkthrough/2.1-History-and-the-Java-port)
	 - [2.2 Boot process and HW devices](../2%20Nachos%20project%20structure%20walkthrough/2.2-Boot-process-and-HW-devices)
	 - [2.3 Threads and scheduling](../2%20Nachos%20project%20structure%20walkthrough/2.3-Threads-and-scheduling)
	 - [2.4 Simulated MIPS processor](../2%20Nachos%20project%20structure%20walkthrough/2.4-Simulated-MIPS-processor)
	 - [2.5 User-level processes](../2%20Nachos%20project%20structure%20walkthrough/2.5-User-level-processes)
	 - [2.6 Configuration options and parameters](../2%20Nachos%20project%20structure%20walkthrough/2.6-Configuration-options-and-parameters)
 - [3 Nachos project phases](#wiki-contents)
	 - [3.1 Phase 1](#wiki-contents)
		 - [3.1.1 Introduction](../3%20Nachos%20project%20phases/3.1%20Phase%201/3.1.1-Introduction)
		 - [3.1.2 Task 1: Implement KThread.join()](../3%20Nachos%20project%20phases/3.1%20Phase%201/3.1.2-Task-1)
		 - [3.1.3 Task 2: Implement condition variables without using semaphores](../3%20Nachos%20project%20phases/3.1%20Phase%201/3.1.3-Task-2)
		 - [3.1.4 Task 3: Remake Alarm class implementation without using busy waiting](../3%20Nachos%20project%20phases/3.1%20Phase%201/3.1.4-Task-3)
		 - [3.1.5 Task 4: Implement synchronous send and receive of one word messages](../3%20Nachos%20project%20phases/3.1%20Phase%201/3.1.5-Task-4)
		 - [3.1.6 Task 5: Implement priority scheduling in Nachos](../3%20Nachos%20project%20phases/3.1%20Phase%201/3.1.6-Task-5)
		 - [3.1.7 Task 6: Solve boat transportation synchronization problem](../3%20Nachos%20project%20phases/3.1%20Phase%201/3.1.7-Task-6)
	 - [3.2 Phase 2](#wiki-contents)
		 - [3.2.1 Introduction](../3%20Nachos%20project%20phases/3.2%20Phase%202/3.2.1-Introduction)
		 - [3.2.2 Task 1: Implement file system calls](../3%20Nachos%20project%20phases/3.2%20Phase%202/3.2.2-Task-1)
		 - [3.2.3 Task 2: Implement support for multiprogramming](../3%20Nachos%20project%20phases/3.2%20Phase%202/3.2.3-Task-2)
		 - [3.2.4 Task 3: Implement multiprogramming system calls](../3%20Nachos%20project%20phases/3.2%20Phase%202/3.2.4-Task-3)
		 - [3.2.5 Task 4: Implement a lottery scheduler](../3%20Nachos%20project%20phases/3.2%20Phase%202/3.2.5-Task-4)

## Nachos project overview
The project for this course is to build an operating system from scratch. We believe that the best way for you to understand operating systems concepts is to build a real operating system and then to experiment with it. To help you get started, we have built a very simple, but functional, operating system called Nachos. Over the course of the semester, your job will be to improve the functionality and performance of Nachos. We expect that you will eventually modify or replace much of what we have written.

The project has four phases, corresponding to four of the major pieces of a modern operating system: 

 1. Thread management
 2. Multiprogramming
 3. Virtual memory
 4. Networking

Some phases build on previous phases, for example, all parts of the project use thread management routines. As far as possible, we have structured the assignments so that you will be able to finish the project even if all of the pieces are not working, but you will get more out of the project if you use your own software. Part of the charm of building operating systems is that you get to "use what you build": if you do a good job in designing and implementing the early phases of the project, that will simplify your task in building later phases.

The end result of the project is to build a distributed application, for instance, a chat client and server, with each user on a different computer connected by a network. But before you do this, you have to build the operating system that the distributed application needs in order to be able to run, that is, you have to build the infrastructure for running distributed programs.

Part of the code we provide is a software emulation of a network of MIPS-like workstations. For instance, our code emulates turning on and off interrupts, taking exceptions and page faults, as well as the actions of physical devices (e.g. a disk, a console, and a network controller).

It is important to realize that while we run Nachos on top of this emulation as a Java program, the code you write and most of the code we provide are exactly the same as if Nachos were running on bare hardware. We run Nachos as a Java program for convenience: it is very portable, it is easier to debug (Java is a type-safe language, and we can use jdb), and so that multiple students can run Nachos at the same time on the same machine. These same reasons apply in industry. It is usually a good idea to test out system code in a simulated environment before running it on potentially flaky hardware.

In order to port Nachos to real hardware, we would have to replace our emulation code with a little bit of machine-dependent code and some physical machines. For example, in phase 1, we provide routines to enable and disable interrupts, on real hardware, the CPU provides these functions. In the network project, we emulate the behavior of a physical network, network send and receive requests instead go to sockets and an interrupt is generated after some period of time. The details of how to make network send and receives requests varies tremendously from network device to network device. In practice, you would want to hide these details behind something like the Network abstraction that we provide.

Unless you work for a really smart company, when you develop operating system software you usually cannot change the hardware to make your life easier. Thus, you are not permitted to change any of our emulation code, although you are permitted to change most of the Nachos code that runs on top of the emulation.
