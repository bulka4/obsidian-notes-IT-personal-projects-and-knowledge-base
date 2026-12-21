Tags: [[_Java]] [[__Programming_languages]]
#Java #ProgrammingLanguages 

# Introduction
If we want to pass a method / function as an argument for another method, we need to specify its **functional interface type**. That type defines:
1. What arguments the method accepts.    
2. What it returns (if anything).

Java provides several standard functional interfaces, and you can also define your own.
# 1. Standard functional interfaces
The most commonly used ones are in `java.util.function`.

|Interface|Arguments|Return value|Example|
|---|---|---|---|
|`Consumer<T>`|One `T`|Nothing (`void`)|`s -> System.out.println(s)`|
|`Function<T, R>`|One `T`|`R`|`s -> s.length()`|
|`Predicate<T>`|One `T`|`boolean`|`s -> s.isEmpty()`|
|`Supplier<T>`|None|`T`|`() -> new Task()`|
|`BiConsumer<T, U>`|Two arguments|Nothing (`void`)|`(a, b) -> a.setName(b)`|
|`BiFunction<T, U, R>`|Two arguments|`R`|`(a, b) -> a + b`|
|`UnaryOperator<T>`|One `T`|Same type `T`|`x -> x * 2`|
|`BinaryOperator<T>`|Two `T` arguments|Same type `T`|`(a, b) -> a + b`|

For example, `Consumer<SagaExecution>` means a function that accepts a `SagaExecution` and returns nothing.

`Function<SagaExecution, String>` means a function that accepts a `SagaExecution` and returns a `String`.