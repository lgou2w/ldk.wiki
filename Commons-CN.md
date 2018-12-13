<a name="commons"></a>

![](https://raw.githubusercontent.com/lgou2w/ldk/develop/.images/ldk-logo.png)

**<p align="center">一个多平台的 lgou2w 开发套件.</p>**

## 目录

* 类型别名

| 别名       | Kotlin （LDK = Kotlin）                  | Java （在 Kotlin 中）    |
| :--------: | :-------------------------------------- | :----------------------- |
| 谓词       | `Predicate<T>` = `(T) -> Boolean`        | `Function1<T, Boolean>` |
| 函数       | `Function<T, R>` = `(T) -> R`            | `Function1<T, R>`       |
| 双参函数   | `BiFunction<T, U, R>` = `(T, U) -> R`    | `Function2<T, U, R>`    |
| 消费者     | `Consumer<T>` = `(T) -> Unit`            | `Function1<T, Unit>`    |
| 应用器     | `Applicator<T>` = `T.() -> Unit`         | `Function1<T, Unit>`    |
| 应用器函数 | `ApplicatorFunction<T, R>` = `T.() -> R` | `Function1<T, R>`       |
| 可回调     | `Callable<T>` = `() -> T`                | `Function<T>`           |
| 可运行     | `Runnable` = `() -> Unit`                | `Function<Void>`        |

* 扩展函数

#### [回到顶部](#commons)
