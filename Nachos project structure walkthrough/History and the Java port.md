# History and the Java port
The Nachos instructional operating system, developed at Berkeley, was first tested on guinea pig students in 1992. The authors intended it to be a simple, yet realistic, project for undergraduate operating systems classes.

The original Nachos, written in a subset of C++ (with a little assembly), ran as a regular UNIX process. It simulated the hardware devices of a simple computer: it had a timer, a console, a MIPS R3000 processor, a disk, and a network link. In order to achieve reasonable performance, the operating system kernel ran natively, while user processes ran on the simulated processor. Because it was simulated, multiple Nachos instances could run on the same physical computer.

## Why port Nachos to Java?
Despite the success of Nachos, there are good reasons to believe that it would be more useful in Java: 

 - Java is much simpler than C++. It is not necessary to restrict Nachos to a subset of the language. Students can understand the whole language.
 - Java is type-safe. C++ is not type-safe. It is possible for a C++ program to perform a legal operation (e.g. writing off the end of an array) such that the operation of the program can no longer be described in terms of the C++ language. This turns out to be a major problem. Some project groups are unable to debug their projects within the allotted time, primarily because of bugs not at all related to operating systems concepts.
 - It is much more reasonable to machine-grade a Java project than a C++ project.
 - Many undergraduate data structures classes now use Java, not C++. Students know Java well.
 - Java is relatively portable. Nachos 4.0 uses unportable assembly to support multithreading. Adding a new target to Nachos 4.0 required writing a bit of additional code for the port.

## Will it work?
One of the first concerns many people have about Java is its speed. The fact, that java programs run more slowly than their C++ equivalents, was maybe undebatable fact in the past, nowadays, thanks to vast improvements in Java Virtual Machine in comparison with first versions of Java, programs written in Java are really close to their C++ equivalents performance vise (sometimes even faster, thanks to smart inlining and runtime optimizations done by compiler).

The downside of the Java is it's bigger memory usage, because it runs on Java Virtual Machine. This was maybe a problem in the distant past, but nowadays, lack of memory is just not an issue anymore (of course, if you are not running on some really old or embedded device).

There are actually a lot more benefits with Java than downsides. Type-safe nature of Java together with great IDEs (IntelliJ, Eclipse, Netbeans to name most popular) available for it, makes it really easy to avoid compile times mistakes and write code faster with excellent code completion. Debugging with these IDEs is also really straightforward. Java has garbage collector to help you with memory management, so you do not need to allocate or free memory explicitly like in C/C++.