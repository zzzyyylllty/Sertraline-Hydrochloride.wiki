# 处理器

## 什么是处理器

在 Sertraline 内部，每一次读取物品等，都会触发一个自定义事件。此时内置的处理器监听器就会工作。当然你也可以自行自制新插件来监听对应事件来实现拓展。

目前我们共有6个内置处理器：

- `sertraline` - 用于处理变量等 Sertraline 提供的功能。
- `minecraft` - Minecraft 1.20.5+ 组件。
- `visual` - 虚拟发包组件，需要 `packetevents`。客户端侧物品组件，为每个玩家提供不同的名称和描述等功能。
- `xbuilder` - TabooLib 提供的 XMaterial 相关工具，无论版本如何，相同的配置总能正确生效。
- `mmo` - 实现类似 MMOItems 的相关功能。需要 `MythicLib`。
- `eco` - 实现类似 EcoItems 的相关功能。需要 `libreforge`。

> [!TIP]
> 我们十分的推荐您使用 `xbuilder` 相关功能而非 `minecraft` 或者 `visual`。这是因为 Minecraft 可能会随时更新组件格式，而每次更新您的服务器的 Minecraft 版本都可能需要完全重写这些内容。而使用 `xbuilder` 则可以确保您的物品组件能够正确应用。

还记得我们刚才创建的 `Embian` 物品吗？

```yml
Embian:
  # XBuilder 处理器
  xbuilder:
    # ...
```

没错，我们用到了 `XBuilder` 处理器。

对于不同处理器请参见对应页面。

## 技术性

你可通过监听事件来注册您自己的物品数据，下面是一个简单的 Kotlin 代码示例，简述了一个新属性“customdata”：

```kotlin
// 基于 TabooLib 开发的附属可以直接@SubscribeEvent。对于普通插件，就像其他事件监听一样，你需要@EventHandler并且注册这个事件监听器。
// 对于 EventPriority 应该避免使用 Monitor，这是因为 Monitor 阶段我们就会保存数据了。
@SubscribeEvent(priority = EventPriority.LOW)
fun itemModuleTest(e: ItemLoadEvent) {

    val prefix = "test" // 你的前缀
    val c = ConfigUtil() // 你可以自己处理，也可以引入我们的ConfigUtil

    // 哪些数据会被保存
    val features = listOf(
        "$prefix:customdata"
    )

    e.itemData.putAll(c.getFeatures(e.arguments, features, e.itemData))
}

```
并且同时你需要在 `Sertraline/internal/mapping` 里面添加对应映射。例如：

```yaml
# 这里可以写简写
test:customdata: # 必须是你在features里面写的ID
  - test:customdata
  - test:custom-data
  - test:customData
```

对于需要在物品生成时进行的处理器，我们提供了一个示例，将物品的名称替换为刚才注册的customdata：

```kotlin
fun testAdapter(item: ItemStack,sItem: ModernSItem,player: Player?): ItemStack {
    val i = item
    val c = AdapterUtil(sItem.data) // 读取物品的数据，其内数据为 {test:customdata="123" ...} 。
    val prefix = "test"
    val meta = i.itemMeta
    val name = c.getTextComponent("$prefix:name", sItem, player)
    if (name != null) meta.displayName(name)
    i.itemMeta = meta
    return i
}
```

最后，你需要通过itemManager注册处理器：
```kotlin
// 请修改你的 Processor ID
itemManager.registerProcessor("test") { sItem, item, player ->
        testAdapter(item, sItem, player)
    }
```

现在你应该能理解处理器的用法了。让我们继续吧。