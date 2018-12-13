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

| 名称                    | Kotlin (LDK = Kotlin)                    | Java (Kotlin)           |
| :---------------------: | :--------------------------------------- | :---------------------- |
| [谓词](#谓词)            | `Predicate<T>` = `(T) -> Boolean`        | `Function1<T, Boolean>` |
| [函数](#函数)            | `Function<T, R>` = `(T) -> R`            | `Function1<T, R>`       |
| [双参函数](#双参函数)    | `BiFunction<T, U, R>` = `(T, U) -> R`    | `Function2<T, U, R>`    |
| [消费者](#消费者)        | `Consumer<T>` = `(T) -> Unit`            | `Function1<T, Unit>`    |
| [应用器](#应用器)        | `Applicator<T>` = `T.() -> Unit`         | `Function1<T, Unit>`    |
| [应用器函数](#应用器函数) | `ApplicatorFunction<T, R>` = `T.() -> R` | `Function1<T, R>`       |
| [可回调](可回调)         | `Callable<T>` = `() -> T`                | `Function<T>`           |
| [可运行](可运行)         | `Runnable` = `() -> Unit`                | `Function<Void>`        |

### 谓词

> `Predicate<T>` 表示一个参数 `T` 的谓词（布尔值函数）。

> 在 `LDK` 中，为 `Predicate<T>`。<br />
> 在 `Kotlin` 中，为 `(T) -> Boolean`。<br />
> 在 `Java` 中，为 `Function1<T, Boolean>`。<br />
> 在 `Java 8` 中，是 `java.util.function.Predicate<T>`。

* Kotlin
```kotlin
val multipleOfTwo : Predicate<Int> = { v -> v % 2 == 0 }
listOf(1, 2, 3, 4, 5)
  .filter(multipleOfTwo)
  .forEach { println(it) } // 1, 3, 5
```

* Java
```java
Function1<Integer, Boolean> multipleOfTwo = (v) -> v % 2 == 0;
List<Integer> list = CollectionsKt.listOf(1, 2, 3, 4, 5);
list = CollectionsKt.filter(list, multipleOfTwo);
list.forEach(System.out::println); // 1, 3, 5
```

## 扩展函数

| 名称             | Kotlin                    | Java                      |
| :--------------- | :------------------------ | :------------------------ |
| notNull          | `T?.notNull`              | `CommonKt.notNull`        |
| applyIfNotNull   | `T?.applyIfNotNull`       | `CommonKt.applyIfNotNull` |
| letIfNotNull     | `T?.letIfNotNull`         | `CommonKt.letIfNotNull`   |
| isTrue           | `Boolean?.isTrue`         | `CommonKt.isTrue`         |
| isFalse          | `Boolean?.isFalse`        | `CommonKt.isFalse`        |
| orTrue           | `Boolean?.orTrue`         | `CommonKt.orTrue`         |
| orFalse          | `Boolean?.orFalse`        | `CommonKt.orFalse`        |
| isLater          | `Comparable<T>.isLater`   | `CommonKt.isLater`        |
| isOrLater        | `Comparable<T>.isOrLater` | `CommonKt.isOrLater`      |
| isRange          | `Comparable<T>.isRange`   | `CommonKt.isRange`        |
| isOrRange        | `Comparable<T>.isOrRange` | `CommonKt.isOrRange`      |

## 委托属性

| 名称               | Kotlin                  | Java                          |
| :----------------- | :---------------------- | :---------------------------- |
| lazyClass          | `by lazyClass`          | `CommonKt.lazyClass`          |
| lazyAnyClass       | `by lazyAnyClass`       | `CommonKt.lazyAnyClass`       |
| lazyAnyOrNullClass | `by lazyAnyOrNullClass` | `CommonKt.lazyAnyOrNullClass` |

## 工具类

| 名称            | Kotlin  | Java |
| :-------------- | :------ | :--- |
| Enums           | `见详情` | `同` |
| Builder         | `见详情` | `同` |
| Valuable        | `见详情` | `同` |
| IteratorChain   | `见详情` | `同` |
| ComparisonChain | `见详情` | `同` |

#### [回到顶部](#commons)
