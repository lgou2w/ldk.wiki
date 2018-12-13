<a name="itemBuilder"></a>

![](https://raw.githubusercontent.com/lgou2w/ldk/develop/.images/ldk-logo.png)

**<p align="center">一个多平台的 lgou2w 开发套件.</p>**

## 物品构建

> 物品构建是自从 `MoonLake` 核心插件一直以来的一个重大意义工具类。原生基于 `ItemStack` 的 `NBT` 标签操作，而不是像 `Bukkit` 那样的 `ItemMeta`。值得一提的是 `LDK` 的 `ItemBuilder` 包装了几乎所有 `ItemMeta` 的操作函数。当然包括它的子类，而且具有跨 `Bukkit` 版本的兼容性。何不尝试一下呢？见[`例子`](#例子)。

* 模块信息
```xml
<module>
  <groupId>com.lgou2w</groupId>
  <artifactId>ldk-bukkit-common</artifactId>
</module>
```

`import com.lgou2w.ldk.bukkit.item.ItemBuilder`

## 目录

* [结构](#结构)
* [例子](#例子)
* [条件函数](#条件函数)
* [通用](#通用)
  * [耐久度](#物品耐久度)
  * [自定义名称](#自定义名称)
  * [本地化名称](#本地化名称)
  * [标签](#标签)
  * [附魔](#附魔)
  * [标志](#标志)
  * [不可破坏](#不可破坏)
  * [属性修改器](#属性修改器)
  * [可破坏方块](#可破坏方块)
  * [可放置方块](#可放置方块)
  * [维修费用](#维修费用)
* 皮革
  * [皮革颜色](#皮革颜色)
* 书本
  * [书本标题](#书本标题)
  * [书本作者](#书本作者)
  * [书本副本](#书本副本)
  * [书本页面](#书本页面)
* [附魔书](#附魔书)
* 玩家头颅
  * [头颅拥有者](#头颅拥有者)
  * [头颅材质值](#头颅材质值)
* 药水
  * [药水颜色](#药水颜色)
  * [基础药水](#基础药水)
  * [自定义药水](#自定义药水)
* 烟花
  * [烟花之星](#烟花之星)
  * [烟花火箭](#烟花火箭)
  * [烟花火箭飞行高度](#烟花火箭飞行高度)

## 结构

> 如果您想继承物品构建，那么您应该继承 `ItemBuilderBase` 抽象类，而不是实现 `ItemBuilder` 接口。

| 名称 | 类型 | 超类 | 可被继承 |
| :------------------ | :---------- | :---------------- | :------ |
| `ItemBuilder`       | `interface` | `Builder`         | `true`  |
| `ItemBuilderBase`   | `abstract`  | `ItemBuilder`     | `true`  |
| `SimpleItemBuilder` | `class`     | `ItemBuilderBase` | `false` |

## 例子

* Kotlin
```kotlin
val itemStack = ItemBuilder.of(Material.IRON_SWORD) // 铁剑
  .setDisplayName("&6自定义名称".toColor()) // 设置自定义名称
  .addLore("标签1", "标签2", "标签...") // 添加标签
  .addEnchantment(Enchantment.SHARPNESS, 3) // 添加附魔（注意，这是 ldk 提供的附魔，具有跨版本兼容
  .addAttribute(AttributeType.ATTACK_SPEED, Operation.ADD_NUMBER, Slot.MAIN_HAND, 1.2) // 修改攻击速度
  .setRepairCost(10) // 设置铁砧维修费用
  .setUnbreakable(true) // 设置不可破坏
  .decreaseDurability(20) // 减少 20 点耐久值
  .setCount(3) // 设置数量为 3
  .build() // 构建成 ItemStack 对象
```

## 条件函数

> `AF<IB, B?>` 将会出现在下面一些内容中。它表示 `ApplicatorFunction<ItemBuilder, Boolean?>` 的简写。将当前 `ItemBuilder` 作为 `this` 应用，需要返回一个 `Boolean?` 的结果。表明一个谓词应用器。由于太长比较占表格，所以缩写了，请注意。

## 通用

> 通用属性表示可以将任何 `Material` 材料类型的物品栈应用。

### 属性

| 名称            | 类型              | 只读    | 可空    | 说明                         |
| :-------------- | :--------------- | :------ | :------ | :-------------------------- |
| **`tag`**       | `NBTTagCompound` | `true`  | `false` | `当前物品栈的标签对象`        |
| `material`      | `Material`       | `true`  | `false` | `当前物品栈的材料类型`        |
| `maxDurability` | `Int`            | `true`  | `false` | `当前物品栈材料的最大耐久度`   |
| `maxStackSize`  | `Int`            | `true`  | `false` | `当前物品栈材料的最大堆叠大小` |
| `count`         | `Int`            | `false` | `false` | `当前物品栈的数量`            |

### 函数

| 名称              | 参数                            | 说明                            |
| :---------------- | :----------------------------- | :------------------------------ |
| **`build`**       | N/A                            | `构建物品栈对象并返回`            |
| **`reBuilder`**   | `Material, Int, Int`           | `以给定参数重建物品构建者对象`     |
| `getCount`        | `(ItemBuilder, Int) -> Unit`   | `获取当前物品栈的数量`            |
| `setCount`        | `Int`                          | `设置当前物品栈的数量`            |
| `setCountIf`      | `Int,`[`AF<IB, B?>`](#条件函数) | `如果条件函数成立，设置物品栈数量` |
| `increaseCount`   | `Int`                          | `将当前物品栈数量增加给定值`       |
| `increaseCountIf` | `Int,`[`AF<IB, B?>`](#条件函数) | `如果条件函数成立，增加物品栈数量` |
| `decreaseCount`   | `Int`                          | `将当前物品栈数量减少给定值`       |
| `decreaseCountIf` | `Int,`[`AF<IB, B?>`](#条件函数) | `如果条件函数成立，减少物品栈数量` |

* Kotlin
```kotlin
ItemBuilder.of(Material.IRON_SWORD)
  // 获取数量
  .getCount { _, count -> println("拥有 $count 数量") }
  // 设置数量
  .setCount(5)
  // 如果物品栈数量为 1 则设置数量为 5
  .setCountIf(5) { count == 1 }
  // 将物品栈数量增加 5 个
  .increaseCount(5)
  // 如果物品栈耐久度是满的，那么数量增加 5 个
  .increaseCountIf(5) { durability == maxDurability }
  // 将物品栈数量减少 5 个
  .decreaseCount(5)
  // 如果物品栈自定义名称为 null，那么数量减少 5 个
  .decreaseCountIf(5) { displayName == null }
```

#### [回到顶部](#itemBuilder)
