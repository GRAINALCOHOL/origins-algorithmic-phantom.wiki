# **🌐语言: | >English< | [简体中文](https://github.com/GRAINALCOHOL/origins-algorithmic-phantom/wiki/Home-(%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87)) |**

<br>

## 💖欢迎来到“算法幻影”的维基百科！

“起源：算法幻影”是一个为基于起源的数据包或整合包创作者而生的模组。

你可以使用此模组简化你的数据包逻辑，甚至更方便地实现更多功能。

有想法但不知道该如何实现？想要兼容其它模组？➡️请[提交Issue](https://github.com/GRAINALCOHOL/origins-algorithmic-phantom/issues)或加入[QQ群](https://qm.qq.com/q/7dsHbosLRK)讨论。

## 📌前置模组

需要安装 Fabric API 和 [Origins](https://github.com/apace100/origins-fabric/) 才可以使用本模组。

本模组中含有联动 [Immersive Massage API](https://github.com/txnimc/ImmersiveMessages) 的内容，还需要额外安装 [TxniLib](https://github.com/txnimc/TxniLib) 才可以使用。

## ℹ️关键信息

>注：
>
>- 对于游戏玩家们来说这个模组什么都没有添加，它相当于一个库模组，主要作为开发工具使用。
>- 以下文案中将使用 ACP 替代动作（Action Type）、条件（Condition Type）和能力类型（Power Type）。

**💭这个模组添加了：**

1. 全新的ACP内容，为了扩展功能，也为了降低逻辑开发难度。
2. 8个新的按键绑定，以便于制作和使用较多主动能力的起源。
3. 多个新的能力徽章，包含序号、字母等。
4. 获得/失去能力时的音效，可配置。

**🛠️这个模组修改/扩展了：**

1. 起源自带的ACP内容，添加了新功能或进行了优化。
2. 使`origins:modify_damage_taken`（Power Type）兼容[受击后伤害免疫](https://zh.minecraft.wiki/w/%E5%8F%97%E5%87%BB%E5%90%8E%E4%BC%A4%E5%AE%B3%E5%85%8D%E7%96%AB)机制，可配置。

## 📑配置文件

`0.3.0`版本前配置文件为`.minecraft/config/oap.json`，与下文的`common.json`中的内容相同  
`0.3.0`版本后配置文件位于`.minecraft/config/oap/`中。

- `common.json`，该文件为本模组的基本配置，如**能力兼容功能**和**能力音效**。

- ~~`pity.json`~~，**已于`0.4.0`版本弃用并由NBT系统接管**。该文件的作用是存储由`oap:random`（Entity Condition Type）产生的保底计数数据。

## 🎲其它

- 本模组基于GPL-3.0协议开源。
- 没有制作其它版本的计划，因为作者还在捣鼓整合包。
- 希望集思广益实现更多功能

