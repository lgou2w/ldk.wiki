<a name="install"></a>

![](https://raw.githubusercontent.com/lgou2w/ldk/develop/.images/ldk-logo.png)

**<p align="center">一个多平台的 lgou2w 开发套件.</p>**

## 安装

> 一切都有一个开始。

* [基础](#基础)
* [手动安装](#手动安装)
* [Bukkit](#bukkit)

## 基础

> 相对 `LDK` 而言，它其实是一个开发套件依赖库。需要注意的是，`LDK` 整个项目都是基于 `Kotlin` 语言开发的。所以如果你的项目是 `Java` 或者其他请注意 `shaded kotlin-stdlib` 依赖库。如果您是基于 `Bukkit` 插件开发的话请参阅 [Bukkit](#bukkit) 安装。

### 项目依赖管理

> `LDK` 整个项目使用的是 `Maven` 项目依赖管理。如果您的项目使用的是 `Maven`、`Gradle`、`sbt` 或 `leiningen` 等等项目依赖管理那么可以使用此方法来管理项目依赖。如果您不知道 `Maven` 是什么或者不想使用项目依赖管理，那么请参阅 [集成开发环境](#集成开发环境) 安装。

**注意，项目的版本会发布在 [`Jitpack`](https://jitpack.io/#lgou2w/ldk) 内，详情请参考。**

* 使用 `Maven` 项目依赖管理
```xml
<!-- 添加 Jitpack 仓库到 pom.xml 中 -->
<repositories>
  <repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
  </repository>
</repositories>
<!-- 添加项目依赖 -->
<dependencies>
  <dependency>
    <groupId>com.github.lgou2w.ldk</groupId> <!-- 在 Jitpack 中唯一的组 Id -->
    <artifactId>${module}</artifactId> <!-- 依赖的模块名，例如 ldk-nbt -->
    <version>${version}</version> <!-- 依赖的版本号，例如 0.1.7-rc -->
    <scope>compile</scope> <!-- 如果使用 shaded 插件，那么将 ldk-nbt 打包到归档内 -->
  </dependency>
  <!-- 当然，你可以添加更多的其他依赖... -->
</dependencies>
```

* 使用 `Gradle` 项目依赖管理
```groovy
allprojects {
  repositories {
    ...
    maven { url 'https://jitpack.io' }
  }
}

dependencies {
  // ${module} 依赖的模块名
  // ${versin} 依赖的版本号
  compile 'com.github.lgou2w.ldk:${module}:${version}'
}
```

* 其他项目依赖请参阅 [`Jitpack`](https://jitpack.io/#lgou2w/ldk) 内容

### 集成开发环境

> 这种方法安装其实就是给开发工具添加本地依赖库。例如 `Intellij IDEA`、`Eclipse` 或 `BetBeans` 等等这些开发工具，可以从下面下载已构建好的归档依赖库。具体如何给开发工具添加依赖库，不再一一说明。

* [`稳定版`](http://www.soulbound.me/job/ldk/) (master)
* [`开发版`](http://www.soulbound.me/job/ldk_Dev) (develop)

非常感谢 [**`@25`**](https://github.com/25) 提供的 `Jenkins CI` 生命周期。

PS.强烈建议使用 `Maven` 或 `Gradle` 项目依赖管理。（雾

## 手动安装

> 当然您也可以克隆 `LDK` 来自己手动构建，甚至您还可以修改源代码来扩展高级功能。

构建准备:

* [Git](https://git-scm.com/)
* [JDK 8](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
* [Maven 3.3+](http://maven.apache.org/download.cgi)

开始构建:

```bash
git clone https://github.com/lgou2w/ldk.git
cd ldk
mvn clean package
```

之后在每个模块内的 `target` 找到已构建好的归档依赖库。

## Bukkit

> 对于 `Bukkit` 来说，`LDK` 显得有点特殊。其实 `LDK` 的前身就是 [`MoonLake`](https://github.com/McMoonLakeDev/MoonLake) 核心插件，只不过已经存档且弃坑了。`LDK` 的出现就是为了解决耦合性，提高扩展性的。回到正题，除去 [`ldk-bukkit-plugin`](https://github.com/lgou2w/ldk/blob/develop/ldk-bukkit/ldk-bukkit-plugin) 模块，其他的 `ldk-bukkit` 模块都是可以单独依赖的。它只不过是为 `Bukkit` 服务端提供了一个 `LDK` 的插件运行时，包含了一些常用的模块，方便其他插件使用和依赖。

**具体包含了哪些常用模块，可以到这里 [`ldk-bukkit-plugin/pom.xml#L28-L113`](https://github.com/lgou2w/ldk/blob/develop/ldk-bukkit/ldk-bukkit-plugin/pom.xml#L28-L113) 查看。**

### 使用项目依赖管理

> 强烈推荐使用此方式。

* Maven
```xml
<dependency>
  <groupId>com.github.lgou2w.ldk</groupId>
  <artifactId>ldk-bukkit-plugin</artifactId>
  <version>${version}</version> <!-- 依赖的版本号，例如 0.1.7-rc -->
  <scope>provided</scope> <!-- 使用 provided 方式和 LDK 插件运行时 -->
</dependency>
```

* Gradle
```groovy
dependencies {
  // ${versin} 依赖的版本号
  // 使用 implementation 方式和 LDK 插件运行时
  implementation 'com.github.lgou2w.ldk:ldk-bukkit-plugin:${version}'
}
```

### 使用本地依赖库

> 这种方式和集成开发环境一样，只不过依赖的就是 `LDK` 已构建好的 `Bukkit` 运行时归档库罢了。操作方式就是从 [`Releases`](https://github.com/lgou2w/ldk/releases) 内下载，然后给开发工具添加依赖即可。

### 最后

1. 给您的 `Bukkit` 插件的 `plugin.yml` 添加 `LDK` 依赖。

```yml
name: 你的插件名
main: 你的插件主类
version: 你的插件版本
depend: [LDK] # 添加 LDK 依赖
...
```

2. 编译并打包您的插件。
3. 下载 [`Releases`](https://github.com/lgou2w/ldk/releases) 已构建好的 `LDK` 插件运行时。
4. 最后将 `LDK` 插件运行时和您的已编译插件放到服务端 `plugins` 内即可。

#### [回到顶部](#install)
