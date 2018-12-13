<a name="commons"></a>

![](https://raw.githubusercontent.com/lgou2w/ldk/develop/.images/ldk-logo.png)

**<p align="center">一个多平台的 lgou2w 开发套件.</p>**

## 目录

* 类型别名

| 别名       | Kotlin （LDK = Kotlin）               | Java （在 Kotlin 中）  | Java 8 （原生）                          |
| :--------: | :----------------------------------- | :--------------------- | :-------------------------------------- |
| 谓词       | `Predicate<T>` = `(T) -> Boolean`    | `Function1<T, Boolean>`| `java.util.function.Predicate<T>`       |
| 函数       | `Function<T, R>` = `(T) -> R`        | `Function1<T, R>`      | `java.util.function.Function<T, R>`     |
| 双参函数   | `BiFunction<T, U, R>` = `(T, U) -> R`| `Function2<T, U, R>`   | `java.util.function.BiFunction<T, U, R>`|
| 消费者     | `Consumer<T>` = `(T) -> Unit`        | `Function1<T, Unit>`   | `java.util.function.Consumer<T>`        |
| 应用器     | `Applicator<T>` = `T.() -> Unit`     | `Function1<T, Unit>`   | `N/A`                                   |
| 应用器函数 | `ApplicatorFunction<T, R>` = `T.() -> R` | `Function1<T, R>`  | `N/A`                                   |
| 可回调     | `Callable<T>` = `() -> T`            | `Function<T>`          | `java.util.concurrent.Callable<T>`      |
| 可运行     | `Runnable` = `() -> Unit`            | `Function<Void>`       | `java.lang.Runnable`                    |

* 扩展函数

#### [回到顶部](#commons)
