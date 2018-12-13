<a name="faq"></a>

![](https://raw.githubusercontent.com/lgou2w/ldk/develop/.images/ldk-logo.png)

**<p align="center">一个多平台的 lgou2w 开发套件.</p>**

## 目录

* [如何下载 `LDK` 插件运行时？](#ldk_bukkit_download)
* [未找到 `kotlin/xxx` 类错误？](#kotlin_no_class_def)

### 如何下载 `LDK` 插件运行时？<a name="ldk_bukkit_download"></a>
问：我该从哪里如何下载到 `LDK` 插件运行时？<br />
答：您可以从这里 [`Releases`](https://github.com/lgou2w/ldk/releases/latest) 或这里 [`Jenkins`](http://www.soulbound.me/job/ldk/lastSuccessfulBuild/artifact/) 下载已构建好的归档。

### 未找到 `kotlin/xxx` 类错误？ <a name="kotlin_no_class_def"></a>
问：项目出现 `Exception in thread "main" java.lang.NoClassDefFoundError: kotlin/xxx` 错误？<br />
答：`LDK` 整个项目都是基于 [`Kotlin`](https://kotlinlang.org) 语言开发的。所以您的项目需要包含 `kotlin-stdlib` 运行库。

#### [回到顶部](#faq)
