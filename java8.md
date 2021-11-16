https://dzone.com/articles/functional-interface-explained-in-detail-introduce

### BinaryOperator: <br/>
https://www.logicbig.com/how-to/code-snippets/jcode-java-functional-interfaces-binaryoperator-andthen.html <br/>
**To Sum elements of list:** https://www.baeldung.com/java-stream-sum#:~:text=The%20second%20method%20for%20calculating,stream()%20.

**ditinct() method of stream:** https://howtodoinjava.com/java8/java-stream-distinct-examples/

## Grouping
**Collectors.mapping():** https://www.javabrahman.com/java-8/java-8-how-to-use-collectors-mapping-collector-with-examples/ <br/>
https://www.javabrahman.com/java-8/java-8-grouping-with-collectors-groupingby-method-tutorial-with-examples/

**Java8 Predefined Functions:** https://medium.com/swlh/understanding-java-8s-consumer-supplier-predicate-and-function-c1889b9423d

New Date and Time API: https://www.journaldev.com/2800/java-8-date-localdate-localdatetime-instant

https://beginnersbook.com/2017/10/java-8-features-with-examples/

**Optional class:** 1. Optional is a container object which may or may not contain a non-null value.<br/>
2. It is a final class
```
Compiled from "Optional.java"
public final class java.util.Optional<T> {
  public static <T> java.util.Optional<T> empty();
  public static <T> java.util.Optional<T> of(T);
  public static <T> java.util.Optional<T> ofNullable(T);
  public T get();
  public boolean isPresent();
  public void ifPresent(java.util.function.Consumer<? super T>);
  public java.util.Optional<T> filter(java.util.function.Predicate<? super T>);
  public <U> java.util.Optional<U> map(java.util.function.Function<? super T, ? extends U>);
  public <U> java.util.Optional<U> flatMap(java.util.function.Function<? super T, java.util.Optional<U>>);
  public T orElse(T);
  public T orElseGet(java.util.function.Supplier<? extends T>);
  public <X extends java.lang.Throwable> T orElseThrow(java.util.function.Supplier<? extends X>) throws X;
  public boolean equals(java.lang.Object);
  public int hashCode();
  public java.lang.String toString();
  static {};
}
```
https://www.interviewbit.com/java-8-interview-questions/

https://beginnersbook.com/2017/10/java-8-optional-class/

https://beginnersbook.com/2017/10/method-references-in-java-8/

https://www.javabrahman.com/java-8/understanding-java-8-streams-operations-intermediate-and-terminal-operations-tutorial-with-examples/

## Default and Static method in Interface:
https://www.baeldung.com/java-static-default-methods