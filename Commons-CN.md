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

| 名称                                |
| :---------------------------------- |
| [Builder](#Builder)                 |
| [Valuable](#Valuable)               |
| [Enums](#Enums)                     |
| [IteratorChain](#IteratorChain)     |
| [ComparisonChain](#ComparisonChain) |

### Builder

**`Builder` 提供了一个 `build` 函数用于构建结果 `R` 类型的构建者函数式接口。**

| 已知实现类             | 说明                                        |
| :-------------------- | :------------------------------------------ |
| ItemBuilder           | 物品构建者，用于快速方便链式的构建物品栈。      |
| FireworkEffectBuilder | 烟花效果构建者，快速方便链式创建烟花效果。      |
| ChatComponentFancy    | 花式聊天组件，快速方便创建多个聊天组件进行连接。 |

### Valuable

**`Valuable` 提供了一个只读的类型 `V` 的成员 `value` 接口。一般用于枚举类，请参考 [Enums](#Enums)。**

* 例子
```kotlin
enum class MyEnum(override val value: Int) : Valuable<Int> {
  FOO(0), BAR(1);
}
val foo = Enums.ofValuableNotNull(MyEnum::class.java, 0) // 0 = FOO.value
println(foo === MyEnum.FOO) // true
println(foo.value) // 0
```

### Enums

**`Enums` 是一个用于快速通过给定的条件以获取指定枚举类的枚举项的工具类。**

| 名称              | 泛型                                       | 参数                                     |
| :---------------- | :---------------------------------------- | :--------------------------------------- |
| of                | `T : Enum<T>`                             | `Class<T>, Predicate<T>, T?`             |
| ofName            | `T : Enum<T>`                             | `Class<T>, String, T?`                   |
| ofOrigin          | `T : Enum<T>`                             | `Class<T>, Int, T?`                      |
| ofValuable        | `V, T where T : Enum<T>, T : Valuable<V>` | `Class<T>, V?, T?`                       |
| ofValuableNotNull | `V, T where T : Enum<T>, T : Valuable<V>` | `Class<T>, V?, T?`                       |
| from              | `T`                                       | `Class<T>, Predicate<Enum<*>>, Enum<*>?` |
| fromName          | `T`                                       | `Class<T>, String, Enum<*>?`             |
| fromOrigin        | `T`                                       | `Class<T>, Int, Enum<*>?`                |
| fromValuable      | `V, T where T : Enum<*>, T : Valuable<V>` | `Class<T>, V?, Enum<*>?`                 |

* 例子
```kotlin
enum class MyEnum(override val value: Int) : Valuable<Int> {
  FOO(233), BAR(666);
}

// of : 从给定的谓词条件匹配
Enums.of(MyEnum::class.java, { it.name == "FOO" }) // MyEnum.FOO

// ofName : 从给定的名称匹配
Enums.of(MyEnum::class.java, "FOO") // MyEnum.FOO, FOO.name == "FOO"

// ofOrigin : 从给定的枚举序数匹配
Enums.ofOrigin(MyEnum::class.java, 1) // MyEnum.BAR, BAR.ordinal == 1

// ofValuable : 从枚举类已实现的 Valuable 接口的 value 值匹配
Enums.ofValuable(MyEnum::class.java, 233) // MyEnum.FOO, FOO.value == 233

// ofValuableNotNull : 从枚举类已实现的 Valuable 接口的 value 值匹配，如果匹配为 null 抛出空指针异常
Enums.ofValuableNotNull(MyEnum::class.java, 666) // MyEnum.BAR, BAR.value == 666
Enums.ofValuableNotNull(MyEnum::class.java, 789) // NullPointerException


// from 开头的函数一般表示是从一个不明的枚举类进行匹配，返回结果 Enum<*>
val clazz : Class<out Enum<*>> = MyEnum::class.java

Enums.from(clazz, { it.name == "FOO" }) // MyEnum.FOO
Enums.fromOrigin(clazz, 1) // MyEnum.BAR, BAR.ordinal == 1
```

### IteratorChain
### ComparisonChain

#### [回到顶部](#commons)
