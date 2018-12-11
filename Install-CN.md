![](https://raw.githubusercontent.com/lgou2w/ldk/develop/.images/ldk-logo.png)

**<p align="center">一个多平台的 lgou2w 开发套件.</p>**

## 安装

> 一切都有一个开始。

* [基础](#基础)
* [Bukkit](#bukkit)
* [手动安装](#手动安装)
* [接下来](#接下来)

## 基础

> 相对 `LDK` 而言，它其实是一个开发套件依赖库。如果您是基于 `Bukkit` 插件开发的话请参阅 [Bukkit](#bukkit) 安装。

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

## Bukkit
## 手动安装
## 接下来

#### [回到顶部](#安装)
