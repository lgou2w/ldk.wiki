<a name="chat"></a>

![](https://raw.githubusercontent.com/lgou2w/ldk/develop/.images/ldk-logo.png)

**<p align="center">一个多平台的 lgou2w 开发套件.</p>**

## 聊天组件

> TODO

* 模块信息
```xml
<module>
  <groupId>com.lgou2w</groupId>
  <artifactId>ldk-chat</artifactId>
</module>
```

`import com.lgou2w.ldk.chat.*`

## 目录

* [结构](#结构)

## 结构

> todo

| 名称                     | 类型         | 超类                     |
| :----------------------- | :---------- | :----------------------- |
| ChatComponent            | `interface` | N/A                      |
| ChatComponentAbstract    | `abstract`  | `ChatComponent`          |
| ChatComponentTranslation | `class`     | `ChatComponentAbstract`  |
| ChatComponentSelector    | `class`     | `ChatComponentAbstract`  |
| ChatComponentKeybind     | `class`     | `ChatComponentAbstract`  |
| ChatComponentScore       | `class`     | `ChatComponentAbstract`  |
| ChatComponentText        | `class`     | `ChatComponentAbstract`  |
| ChatComponentFancy       | `class`     | `Builder<ChatComponent>` |
| ChatSerializer           | `object`    | N/A                      |
| ChatClickEvent           | `class`     | N/A                      |
| ChatHoverEvent           | `class`     | N/A                      |
| ChatStyle                | `class`     | N/A                      |
| ChatAction               | `enum`      | `Valuable<Int>`          |
| ChatColor                | `enum`      | `Valuable<Char>`         |

#### [回到顶部](#chat)
