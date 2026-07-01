###### 1\. Core Architecture: How Java Works

Unlike purely compiled languages (like C++) or purely interpreted languages (like JavaScript), 
Java uses a two-stage system of compilation and interpretation.

* Source Code (.java): You write human-readable code.

* Compiler (javac): The Java compiler translates your source code into an intermediate form called 
Bytecode (.class files). Bytecode is not machine code; it is a set of highly optimized instructions 
designed for the Java Virtual Machine.

* Java Virtual Machine (JVM): The JVM is the heart of Java's portability. Every operating system 
(Windows, Mac, Linux) has its own specific JVM. The JVM interprets the bytecode (often using a 
Just-In-Time or JIT compiler) into the native machine code of the host computer.



###### 2\. Key Features of Java

* Platform Independence: Because the bytecode runs on the JVM, the same Java program can run on any 
device or operating system that has a compatible JVM installed.

* Object-Oriented (OOP): In Java, everything is centered around "objects" that represent real-world entities.

* Robust and Secure: Java handles memory management automatically and lacks "pointers" 
(which are prone to unauthorized memory access in languages like C), making it highly secure.

* Multithreaded: Java has built-in support for writing programs that can perform multiple tasks concurrently.



###### 3\. Fundamental Components: JDK vs. JRE vs. JVM

|Component|What it stands for|Purpose / What it contains|
|-|-|-|
|JVM|Java Virtual Machine|Executes the bytecode. It is only a runtime environment.|
|JRE|Java Runtime Environment|Contains the JVM + Libraries required to run Java programs.|
|JDK|Java Development Kit|Contains the JRE + Development Tools (like javac, debugger) required to write and compile Java programs.|



###### 4\. Memory Management: The Garbage Collector

In older languages, developers had to manually allocate and free up computer memory, which often led to 
bugs and memory leaks. Java solves this with an automatic Garbage Collector (GC). The GC runs in the 
background and automatically destroys objects that are no longer being used or referenced by the program, 
freeing up memory seamlessly.