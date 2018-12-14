<a name="commons"></a>

![](https://raw.githubusercontent.com/lgou2w/ldk/develop/.images/ldk-logo.png)

**<p align="center">一个多平台的 lgou2w 开发套件.</p>**

## 公用扩展

> 公用扩展是 `LDK` 中最基础的模块，其他高阶模块都会依赖使用。并且一些内联函数、扩展函数都会使用这些类型别名，来实现高阶的函数式编程。

* 模块信息
```xml
<module>
  <groupId>com.lgou2w</groupId>
  <artifactId>ldk-common</artifactId>
</module>
```

## 目录

* [类型别名](#类型别名)
* [扩展函数](#扩展函数)
* [委托属性](#委托属性)
* [工具类](#工具类)

## 类型别名

| 名称                    | Kotlin (LDK = Kotlin)                    | Java (kotlin-stdlib)    |
| :---------------------: | :--------------------------------------- | :---------------------- |
| [谓词](#谓词)            | `Predicate<T>` = `(T) -> Boolean`        | `Function1<T, Boolean>` |
| [函数](#函数)            | `Function<T, R>` = `(T) -> R`            | `Function1<T, R>`       |
| [双参函数](#双参函数)    | `BiFunction<T, U, R>` = `(T, U) -> R`    | `Function2<T, U, R>`    |
| [消费者](#消费者)        | `Consumer<T>` = `(T) -> Unit`            | `Function1<T, Unit>`    |
| [应用器](#应用器)        | `Applicator<T>` = `T.() -> Unit`         | `Function1<T, Unit>`    |
| [应用器函数](#应用器函数) | `ApplicatorFunction<T, R>` = `T.() -> R` | `Function1<T, R>`       |
| [可回调](#可回调)        | `Callable<T>` = `() -> T`                | `Function0<T>`           |
| [可运行](#可运行)        | `Runnable` = `() -> Unit`                | `Function0<Unit>`        |

### 谓词

**`Predicate<T>` 表示一个参数 `T` 的谓词（布尔值函数）。**

> 在 `LDK` 中，为 `Predicate<T>`。<br />
> 在 `Kotlin` 中，为 `(T) -> Boolean`。<br />
> 在 `Java` 中，为 `Function1<T, Boolean>`。<br />
> 在 `Java 8` 中，是 `java.util.function.Predicate<T>`。

* Kotlin
```kotlin
val multipleOfTwo : Predicate<Int> = { v -> v % 2 == 0 }
listOf(1, 2, 3, 4, 5)
  .filter(multipleOfTwo)
  .forEach { println(it) } // 2, 4
```

* Java
```java
Function1<Integer, Boolean> multipleOfTwo = (v) -> v % 2 == 0;
List<Integer> list = CollectionsKt.listOf(1, 2, 3, 4, 5);
list = CollectionsKt.filter(list, multipleOfTwo);
list.forEach(System.out::println); // 2, 4
```

### 函数

**`Function<T, R>` 表示接受一个参数 `T` 并生成结果 `R` 的函数。**

> 在 `LDK` 中，为 `Function<T, R>`。<br />
> 在 `Kotlin` 中，为 `(T) -> R`。<br />
> 在 `Java` 中，为 `Function1<T, R>`。<br />
> 在 `Java 8` 中，是 `java.util.function.Function<T, R>`。

* Kotlin
```kotlin
val transform : Function<Int, Int> = { v -> v * v }
listOf(1, 2, 3, 4, 5)
  .map(transform)
  .forEach { println(it) } // 1, 4, 9, 16, 25
```

* Java
```java
Function1<Integer, Integer> transform = (v) -> v * v;
List<Integer> list = CollectionsKt.listOf(1, 2, 3, 4, 5);
list = CollectionsKt.map(list, transform);
list.forEach(System.out::println); // 1, 4, 9, 16, 25
```

### 双参函数

**`BiFunction<T, U, R>` 表示接受两个参数 `T` 和 `U` 并生成结果 `R` 的函数。**

> 在 `LDK` 中，为 `BiFunction<T, U, R>`。<br />
> 在 `Kotlin` 中，为 `(T, U) -> R`。<br />
> 在 `Java` 中，为 `Function2<T, U, R>`。<br />
> 在 `Java 8` 中，是 `java.util.function.BiFunction<T, U, R>`。

* 略

### 消费者

**`Consumer<T>` 表示接受单个输入参数 `T` 并且不返回任何结果的操作。**

> 在 `LDK` 中，为 `Consumer<T>`。<br />
> 在 `Kotlin` 中，为 `(T) -> Unit`。<br />
> 在 `Java` 中，为 `Function1<T, Unit>`。<br />
> 在 `Java 8` 中，是 `java.util.function.Function<T, Void>`。

* Kotlin
```kotlin
val print : Consumer<Int> = { v -> println(v) }
listOf(1, 2, 3, 4, 5)
  .forEach(print) // 1, 2, 3, 4, 5
```

* Java
```java
Function1<Integer, Unit> print = (v) -> {
  System.out.println(v);
  return Unit.INSTANCE;
};
List<Integer> list = CollectionsKt.listOf(1, 2, 3, 4, 5);
CollectionsKt.forEach(list, print); // 1, 2, 3, 4, 5
```

### 应用器

**`Applicator<T>` 表示在作用域使用 `this` 作为参数 `T` 并且不返回任何结果的操作。**

> 在 `LDK` 中，为 `Applicator<T>`。<br />
> 在 `Kotlin` 中，为 `T.() -> Unit`。<br />
> 在 `Java` 中，为 `Function1<T, Unit>`。<br />
> 在 `Java 8` 中，是 `java.util.function.Function<T, Void>`。

* Kotlin
```kotlin
val applicator : Applicator<Int> = { println(this) }
listOf(1, 2, 3, 4, 5)
  .forEach(applicator) // 1, 2, 3, 4, 5
```

* Java 略

### 应用器函数

**`ApplicatorFunction<T, R>` 表示在作用域使用 `this` 作为参数 `T` 并生成结果 `R` 的函数。**

> 在 `LDK` 中，为 `ApplicatorFunction<T, R>`。<br />
> 在 `Kotlin` 中，为 `T.() -> R`。<br />
> 在 `Java` 中，为 `Function1<T, R>`。<br />
> 在 `Java 8` 中，是 `java.util.function.Function<T, R>`。

* Kotlin
```kotlin
val applicator : ApplicatorFunction<Int, Int> = { this + 1 }
listOf(1, 2, 3, 4, 5)
  .map(applicator)
  .forEach { println(it) } // 2, 3, 4, 5, 6
```

* Java 略

### 可回调

**`Callable<T>` 表示一个具有返回结果 `T` 的回调函数。**

> 在 `LDK` 中，为 `Callable<T>`。<br />
> 在 `Kotlin` 中，为 `() -> T`。<br />
> 在 `Java` 中，为 `Function0<T>`。<br />
> 在 `Java` 中，是 `java.util.concurrent.Callable<T>`。

* 略

### 可运行

**`Runnable` 表示一个可被直接运行的函数。**

> 在 `LDK` 中，为 `Runnable`。<br />
> 在 `Kotlin` 中，为 `() -> Unit`。<br />
> 在 `Java` 中，为 `Function0<Unit>`。<br />
> 在 `Java` 中，是 `java.lang.Runnable`。

* 略

## 扩展函数

| 名称                               | Kotlin                    | Java                      |
| :--------------------------------- | :------------------------ | :------------------------ |
| [notNull](#notNull)                | `T?.notNull`              | `CommonKt.notNull`        |
| [applyIfNotNull](applyIfNotNull)   | `T?.applyIfNotNull`       | `CommonKt.applyIfNotNull` |
| [letIfNotNull](#letIfNotNull)      | `T?.letIfNotNull`         | `CommonKt.letIfNotNull`   |
| [isTrue](#isTrue)                  | `Boolean?.isTrue`         | `CommonKt.isTrue`         |
| [isFalse](#isFalse)                | `Boolean?.isFalse`        | `CommonKt.isFalse`        |
| [orTrue](#orTrue)                  | `Boolean?.orTrue`         | `CommonKt.orTrue`         |
| [orFalse](#orFalse)                | `Boolean?.orFalse`        | `CommonKt.orFalse`        |
| [isLater](#isLater)                | `Comparable<T>.isLater`   | `CommonKt.isLater`        |
| [isOrLater](#isOrLater)            | `Comparable<T>.isOrLater` | `CommonKt.isOrLater`      |
| [isRange](#isRange)                | `Comparable<T>.isRange`   | `CommonKt.isRange`        |
| [isOrRange](#isOrRange)            | `Comparable<T>.isOrRange` | `CommonKt.isOrRange`      |

### notNull
### applyIfNotNull
### letIfNotNull
### isTrue
### isFalse
### orTrue
### orFalse
### isLater
### isOrLater
### isRange
### isOrRange

## 委托属性

| 名称                                      | Kotlin                  | Java                          |
| :---------------------------------------- | :---------------------- | :---------------------------- |
| [lazyClass](#lazyClass)                   | `by lazyClass`          | `CommonKt.lazyClass`          |
| [lazyAnyClass](#lazyAnyClass)             | `by lazyAnyClass`       | `CommonKt.lazyAnyClass`       |
| [lazyAnyOrNullClass](#lazyAnyOrNullClass) | `by lazyAnyOrNullClass` | `CommonKt.lazyAnyOrNullClass` |

### lazyClass
### lazyAnyClass
### lazyAnyOrNullClass

## 工具类

| 名称                                | Kotlin  | Java |
| :---------------------------------- | :------ | :--- |
| [Enums](#Enums)                     | `见详情` | `同` |
| [Builder](#Builder)                 | `见详情` | `同` |
| [Valuable](#Valuable)               | `见详情` | `同` |
| [IteratorChain](#IteratorChain)     | `见详情` | `同` |
| [ComparisonChain](#ComparisonChain) | `见详情` | `同` |

### Enums
### Builder
### Valuable
### IteratorChain
### ComparisonChain

#### [回到顶部](#commons)
