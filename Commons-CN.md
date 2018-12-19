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
| [可回调](#可回调)        | `Callable<T>` = `() -> T`                | `Function0<T>`          |
| [可运行](#可运行)        | `Runnable` = `() -> Unit`                | `Function0<Unit>`       |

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

| 名称                              | Kotlin                    | Java                      |
| :-------------------------------- | :------------------------ | :------------------------ |
| [notNull](#notNull)               | `T?.notNull`              | `CommonKt.notNull`        |
| [applyIfNotNull](#applyIfNotNull) | `T?.applyIfNotNull`       | `CommonKt.applyIfNotNull` |
| [letIfNotNull](#letIfNotNull)     | `T?.letIfNotNull`         | `CommonKt.letIfNotNull`   |
| [isTrue](#isTrue)                 | `Boolean?.isTrue`         | `CommonKt.isTrue`         |
| [isFalse](#isFalse)               | `Boolean?.isFalse`        | `CommonKt.isFalse`        |
| [orTrue](#orTrue)                 | `Boolean?.orTrue`         | `CommonKt.orTrue`         |
| [orFalse](#orFalse)               | `Boolean?.orFalse`        | `CommonKt.orFalse`        |
| [isLater](#isLater)               | `Comparable<T>.isLater`   | `CommonKt.isLater`        |
| [isOrLater](#isOrLater)           | `Comparable<T>.isOrLater` | `CommonKt.isOrLater`      |
| [isRange](#isRange)               | `Comparable<T>.isRange`   | `CommonKt.isRange`        |
| [isOrRange](#isOrRange)           | `Comparable<T>.isOrRange` | `CommonKt.isOrRange`      |

### notNull

**`notNull` 表示接受一个参数 `T`，如果参数为 `null` 则抛出空指针异常。**

* Kotlin
```kotlin
var str : String? = null
str.notNull() // 空指针异常：NPE

str = "Hello"
val value : String = str.notNull()
println(value) // Hello
```

* Java
```java
String str = null;
CommonKt.notNull(str); // 空指针异常：NPE
```

### applyIfNotNull

**`applyIfNotNull` 表示接受一个参数 `T`，如果参数不为 `null` 则调用给定的[应用器](#应用器)。**

* Kotlin
```kotlin
var str : String? = null
str.applyIfNotNull { println(this) } // 什么都不会发生，因为 str 是 null

str = "HelloWorld!"
str.applyIfNotNull { println(this) } // HelloWorld
```

* Java
```java
String str = null;
CommonKt.applyIfNotNull(str, v -> {
  System.out.println(v);
  return Unit.INSTANCE;
}); // 同理，什么事都没发生，因为 str 为 null
```

### letIfNotNull

**`letIfNotNull` 表示接受一个参数 `T`，如果参数不为 `null` 则调用给定的[应用器函数](#应用器函数)，并返回结果 `R`。如果参数为 `null` 则返回结果 `R` 的 `null` 值。**

* Kotlin
```kotlin
var str : String? = null
str.letIfNotNull { this + "str2" } // null，因为 str 是 null

str = "123456"
str.letIfNotNull { this.toInt() } // 123456，结果类型应为：Int?
```

* Java
```java
String str = "123456";
Integer value = CommonKt.letIfNotNull(str, Integer::parseInt);
// 123456
```

### isTrue

**`isTrue` 表示接受一个 `Boolean` 参数，如果参数不为 `null` 并且为 `true`，那么结果为 `true`。**

* Kotlin
```kotlin
var v : Boolean? = null
v.isTrue() // false
true.isTrue() // true
false.isTrue() // false
```

* Java
```java
Boolean v = null;
CommonKt.isTrue(v); // false
```

### isFalse

**`isFalse` 表示接受一个 `Boolean` 参数，如果参数为 `null` 或者为 `false`，那么结果为 `true`。**

* Kotlin
```kotlin
var v : Boolean? = null
v.isFalse() // true
true.isFalse() // false
false.isFalse() // true
```

* Java
```java
Boolean v = null;
CommonKt.isFalse(v); // true
```
### orTrue

**`orTrue` 表示接受一个 `Boolean` 参数，如果参数为 `null` 或者为 `true`，那么结果为 `true`。**

* Kotlin
```kotlin
var v : Boolean? = null
v.orTrue() // true
true.orTrue() // true
false.orTrue() // false
```

* Java
```java
Boolean v = null;
CommonKt.orTrue(v); // true
```

### orFalse

**`orFalse` 表示接受一个 `Boolean` 参数，如果参数为 `null` 或者为 `false`，那么结果为 `false`。**

* Kotlin
```kotlin
var v : Boolean? = null
v.orFalse() // false
true.orFalse() // true
false.orFalse() // false
```

* Java
```java
Boolean v = null;
CommonKt.orFalse(v); // false
```

### isLater

**`isLater` 表示接受一个 `Comparable<T>` 子类参数 `C`，如果是在给定参数 `other` 之后，那么返回 `true`。**

* Kotlin
```kotlin
"z".isLater("b") // true
"a".isLater("z") // false
```

* Java
```java
CommonKt.isLater("z", "b"); // true
CommonKt.isLater("a", "z"); // false
```

### isOrLater

**`isOrLater` 表示接受一个 `Comparable<T>` 子类参数 `C`，如果是在给定参数 `other` 相等或之后，那么返回 `true`。**

* Kotlin
```kotlin
"z".isOrLater("b") // true
"b".isOrLater("b") // true
```

* Java
```java
CommonKt.isOrLater("z", "b"); // true
CommonKt.isOrLater("b", "b"); // true
```

### isRange

**`isRange` 表示接受一个 `Comparable<T>` 子类参数 `C`，如果是在给定参数 `min` 和 `max` 之间，那么返回 `true`。**

* Kotlin
```kotlin
"b".isRange("a", "c") // true
"b".isRange("a", "b") // false
```

* Java
```java
CommonKt.isRange("b", "a", "c"); // true
CommonKt.isRange("b", "a", "b"); // false
```

### isOrRange

**`isOrRange` 表示接受一个 `Comparable<T>` 子类参数 `C`，如果是在给定参数 `min` 和 `max` 相等或之间，那么返回 `true`。**

* Kotlin
```kotlin
"b".isOrRange("a", "c") // true
"b".isOrRange("a", "b") // true
```

* Java
```java
CommonKt.isOrRange("b", "a", "c"); // true
CommonKt.isOrRange("b", "a", "b"); // true
```

## 委托属性

| 名称                                      | Kotlin                  | Java                          |
| :---------------------------------------- | :---------------------- | :---------------------------- |
| [lazyClass](#lazyClass)                   | `by lazyClass`          | `CommonKt.lazyClass`          |
| [lazyAnyClass](#lazyAnyClass)             | `by lazyAnyClass`       | `CommonKt.lazyAnyClass`       |
| [lazyAnyOrNullClass](#lazyAnyOrNullClass) | `by lazyAnyOrNullClass` | `CommonKt.lazyAnyOrNullClass` |

### lazyClass

**`lazyClass` 表示用于延迟加载一个类型 `Class<T>` 的委托属性。**

* Kotlin
```kotlin
val clazz by lazyClass { String::class.java }
println(clazz) // class java.lang.String
```

* Java
```java
LazyClass<String> clazz = CommonKt.lazyClass(() -> String.class);
System.out.println(clazz) // class java.lang.String
```

### lazyAnyClass

**`lazyAnyClass` 表示用于延迟加载一个类型 `Class<*>` 的委托属性。**

* Kotlin
```kotlin
val clazz by lazyAnyClass { Class.forName("java.lang.String") }
println(clazz) // class java.lang.String
```

* Java
```java
LazyAnyClass clazz = CommonKt.lazyAnyClass(() -> String.class);
System.out.println(clazz) // class java.lang.String
```

### lazyAnyOrNullClass

**`lazyAnyOrNullClass` 表示用于延迟加载一个类型 `Class<*>` 或 `null` 值的委托属性。**

* Kotlin
```kotlin
val clazz by lazyAnyOrNullClass { null }
println(clazz) // null
```

* Java
```java
LazyAnyOrNullClass clazz = CommonKt.lazyAnyOrNullClass(() -> null);
System.out.println(clazz) // null
```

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
