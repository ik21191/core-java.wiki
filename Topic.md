## ClassLoader:
https://www.geeksforgeeks.org/classloader-in-java/

## Inner Class:
https://www.geeksforgeeks.org/inner-class-java/ <br/>
https://www.geeksforgeeks.org/anonymous-inner-class-java/

## Immutable Classes:
Immutable objects are those objects whose state can not be changed once created. Class whose objects possess this characteristic can be termed as immutable class.
For example : String , Integer.

https://java2blog.com/immutable-class-interview-questions/

https://github.com/ik21191/core-java/blob/master/basic/src/main/java/com/mypack/ImmutableTest.java

https://dzone.com/articles/how-to-create-an-immutable-class-in-java

https://www.journaldev.com/129/how-to-create-immutable-class-in-java

## Cloning: 
**Copy constructor** : https://www.baeldung.com/java-copy-constructor#:~:text=A%20copy%20constructor%20in%20a,copy%20of%20an%20existing%20object.

## Enum:
A Java Enum is a special Java type used to define collections of constants. More precisely, a Java enum type is a special kind of Java class. An enum can contain constants, methods etc. Java enums were added in Java 5.
<br/>http://tutorials.jenkov.com/java/enums.html
<br/>https://www.geeksforgeeks.org/enum-in-java/
https://gorbeia.wordpress.com/2015/03/11/java-enums-vs-constants/
<br/>Sample code
https://github.com/ik21191/core-java/blob/master/basic/src/main/java/com/mypack/basic/SemesterTest.java

## Generics: 
Generics was first introduced in Java5. Generic programming enables the programmer to create classes, interfaces and methods in which type of data is specified as a parameter. It provides a facility to write an algorithm independent of any specific type of data. Generics also provide type safety. Type safety means ensuring that an operation is being performed on the right type of data before executing that operation.
<br/>https://www.studytonight.com/java/generic-in-java.php

_**Annotation**_ : https://beginnersbook.com/2014/09/java-annotations/

## Garbage Collection:
https://stackify.com/what-is-java-garbage-collection/<br/>
In Java, when a developer wants to create and use a new object using, e.g. new Integer(5), he doesn't have to allocate memory – this is being taken care of by the Java Virtual Machine (JVM). During the life of the application JVM periodically checks which objects in memory are still being used and which are not. Unused objects can be discarded and memory reclaimed and reused again. This process is called garbage collection and the corresponding piece of JVM is called Garbage Collector, or GC.

_**Memory leak in Java is a situation where some objects are not used by application any more, but GC fails to recognize them as unused.**_

As a result, these objects remain in memory indefinitely reducing the amount of memory available to the application.

_**Reference**_: https://dzone.com/articles/what-memory-leak-java<br/>
Explain with Diagram and program: https://stackify.com/memory-leaks-java/

_**Garbage Collection Questions**_: http://www.baeldung.com/java-memory-management-interview-questions

Finalize() method: https://www.geeksforgeeks.org/g-fact-24-finalfinally-and-finalize-in-java/<br/>
**Garbage collector types:** https://www.javatpoint.com/types-of-garbage-collector-in-java


## Java Memory Model:
https://www.journaldev.com/2856/java-jvm-memory-model-memory-management-in-java <br/>
https://dzone.com/articles/understanding-the-java-memory-model-and-the-garbag <br/>
http://tutorials.jenkov.com/java-concurrency/java-memory-model.html<br/>
https://www.baeldung.com/java-permgen-metaspace

## Serialization:
https://howtodoinjava.com/core-java/serialization/serialversionuid-in-java-and-related-fast-facts/<br/>
http://java-questions.com/Serialization-interview-questions.html<br/>
https://javapapers.com/core-java/customize-default-serialization-protocol/<br/>
https://javabeginnerstutorial.com/core-java-tutorial/transient-vs-static-variable-java/<br/>
_**Externalisation**_: https://www.codejava.net/java-se/file-io/understanding-java-externalization-with-examples

## Design Pattern:
https://howtodoinjava.com/gang-of-four-java-design-patterns/

### 1. Creational Design Pattern:
Creational Design Patterns focus on the process of object creation or problems related to object creation. The _**new**_ operator is often considered harmful as it scatters objects all over the application. Over time it can become challenging to change an implementation because classes become tightly coupled.

Creational Design Patterns address this issue by decoupling the client entirely from the actual initialization process.

https://www.baeldung.com/creational-design-patterns <br/>
**Factory design pattern :** We use factory design patter to create objects without specifying concrete classes and the responsibility of object creation given to some specialized factory class or sub class.<br/>
https://www.journaldev.com/1827/java-design-patterns-example-tutorial<br/>
https://www.journaldev.com/1392/factory-design-pattern-in-java/amp<br/>

**Abstract Factory or Factory of factories :**

**Singleton Design Pattern**<br/>
https://javatechonline.com/singleton-design-pattern-in-java-with-all-scenarios/<br/>
https://www.geeksforgeeks.org/singleton-design-pattern/

**Builder Design Patter**<br/>
https://howtodoinjava.com/design-patterns/creational/builder-pattern-in-java/#:~:text=The%20builder%20pattern%20is%20a,object%20it%20is%20to%20create.<br/>
https://dzone.com/articles/design-patterns-the-builder-pattern<br/>

### 2. Structural Design Patterns:
**Decorator patter** https://dzone.com/articles/decorator-design-pattern-in-java <br/>
**Facade Design Pattern**: https://howtodoinjava.com/design-patterns/structural/facade-design-pattern/


### 3. Behavioral Design Patterns:
**Strategy Design Patter**<br/>
https://howtodoinjava.com/design-patterns/behavioral/strategy-design-pattern/
