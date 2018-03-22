_**Enum**_ : A Java Enum is a special Java type used to define collections of constants. More precisely, a Java enum type is a special kind of Java class. An enum can contain constants, methods etc. Java enums were added in Java 5.
<br/>Reference : http://tutorials.jenkov.com/java/enums.html
<br/>https://www.geeksforgeeks.org/enum-in-java/
<br/>Sample code
<br/>https://github.com/ik21191/core-java/tree/master/src/main/java/com/mypack/enums

_**Immutable Object/Class**_ : An object is immutable if its state cannot change after construction. Immutable objects don’t expose any way for other objects to modify their state; the object’s fields are initialized only once inside the constructor and never change again.

_**Reference**_ : https://dzone.com/articles/how-to-create-an-immutable-class-in-java

_**Generics**_ : Generics was first introduced in Java5. Generic programming enables the programmer to create classes, interfaces and methods in which type of data is specified as a parameter. It provides a facility to write an algorithm independent of any specific type of data. Generics also provide type safety. Type safety means ensuring that an operation is being performed on the right type of data before executing that operation.

**Reference**
<br/>https://www.studytonight.com/java/generic-in-java.php

_**Anonymous Inner Class**_

_**Serialization**_: <br/>
https://howtodoinjava.com/core-java/serialization/serialversionuid-in-java-and-related-fast-facts/<br/>

Association explanation:
https://www.thoughtco.com/association-2034002

How many objects are created during inheritance: https://www.geeksforgeeks.org/gfact-52-java-object-creation-of-inherited-classes/

_**Thread **_ : A program can be divided into a number of small processes. Each small process can be addressed as a single thread (a lightweight process). You can think of a lightweight process as a virtual CPU that executes code or system calls. You usually do not need to concern yourself with lightweight processes to program with threads. Multithreaded programs contain two or more threads that can run concurrently and each thread defines a separate path of execution. This means that a single program can perform two or more tasks simultaneously. For example, one thread is writing content on a file at the same time another **thread** is performing spelling check.

In Java, the word thread means two different things.

An instance of **Thread** class.
or, A thread of execution.
An instance of **Thread** class is just an object, like any other object in java. But a thread of execution means an individual "lightweight" process that has its own call stack. In java each thread has its own call stack.

![thread-call-stack](https://github.com/ik21191/core-java/blob/master/staticFiles/thread-call-stack.jpg)

_**Thread Communication**_
<br/>Reference : https://www.studytonight.com/java/interthread-communication

**Thread: Monitor and Lock real example<br/>**
https://www.programcreek.com/2011/12/monitors-java-synchronization-mechanism/

http://www.javacreed.com/understanding-threads-monitors-and-locks/
