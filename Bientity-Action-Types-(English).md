# **🌐Language : | >English< | [简体中文](https://github.com/GRAINALCOHOL/origins-algorithmic-phantom/wiki/Bientity-Action-Types-(%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87)) |**

### ℹ️Damage by Attribute

根据动作实体的属性值对目标实体造成伤害。

类型 ID: `oap:damage_by_attribute`

>**⚠️注：**
>
>- 当`mode`为非法值时，将直接使用属性基础值

**字段解释：**

|        字段        |   类型   |  默认值  |                             描述                             |
|:------------------:|:--------:|:-------:|:-----------------------------------------------------------:|
|      attribute     |  [标识符](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)  |  `null`  | 用于计算伤害量的属性ID                                 |
|        mode        |  字符串  | `multiply` | 运算方式，接受`add`、`scale`或`multiply`                    |
|       amount       |  浮点数  |  1.0    | 参与计算的数值                                                |
|    damage_type     |  [标识符](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)  |  `null` | [伤害类型](https://zh.minecraft.wiki/w/%E4%BC%A4%E5%AE%B3%E7%B1%BB%E5%9E%8B)                                            |
| allow_self_damage  |  布尔值  | `true`  | 当发起者和目标是同一目标时是否允许造成伤害                               |

---