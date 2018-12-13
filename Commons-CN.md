<a name="commons"></a>

![](https://raw.githubusercontent.com/lgou2w/ldk/develop/.images/ldk-logo.png)

**<p align="center">一个多平台的 lgou2w 开发套件.</p>**

## 公用扩展

> 公用扩展是 `LDK` 中最基本的模块，其他高阶模块基本都会依赖使用。并且一些内联函数、扩展函数都会使用这些类型别名，来实现函数式编程。

* 模块信息
```xml
<module>
  <groupId>com.github.lgou2w.ldk</groupId>
  <artifactId>ldk-common</artifactId>
</module>
```

### 类型别名

| 名称       | Kotlin (LDK = Kotlin)                    | Java                    |
| :--------: | :-------------------------------------- | :----------------------- |
| 谓词       | `Predicate<T>` = `(T) -> Boolean`        | `Function1<T, Boolean>` |
| 函数       | `Function<T, R>` = `(T) -> R`            | `Function1<T, R>`       |
| 双参函数   | `BiFunction<T, U, R>` = `(T, U) -> R`    | `Function2<T, U, R>`    |
| 消费者     | `Consumer<T>` = `(T) -> Unit`            | `Function1<T, Unit>`    |
| 应用器     | `Applicator<T>` = `T.() -> Unit`         | `Function1<T, Unit>`    |
| 应用器函数 | `ApplicatorFunction<T, R>` = `T.() -> R` | `Function1<T, R>`       |
| 可回调     | `Callable<T>` = `() -> T`                | `Function<T>`           |
| 可运行     | `Runnable` = `() -> Unit`                | `Function<Void>`        |

### 扩展函数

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

### 委托

| 名称               | Kotlin                  | Java                          |
| :----------------- | :---------------------- | :---------------------------- |
| lazyClass          | `by lazyClass`          | `CommonKt.lazyClass`          |
| lazyAnyClass       | `by lazyAnyClass`       | `CommonKt.lazyAnyClass`       |
| lazyAnyOrNullClass | `by lazyAnyOrNullClass` | `CommonKt.lazyAnyOrNullClass` |

#### [回到顶部](#commons)
