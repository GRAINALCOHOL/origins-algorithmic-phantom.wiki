### 🌐语言

**| [English](https://github.com/GRAINALCOHOL/origins-algorithmic-phantom/wiki/Entity-Action-Types-(English)) | >简体中文< |**

---

### ℹ️应用随机状态效果

随机选取指定数量的状态效果并应用。

类型 ID: `oap:apply_random_status_effect`

**字段解释：**

|      字段     |   类型  |  默认值  |                  描述                 |
|:-------------:|:-------:|:-------:|:-------------------------------------:|
|     amount    |   整数  |    1    |          将要应用的状态效果数量         |
|  max_duration |   整数  |   600   |        最大持续时间，以tick为单位       |
|  min_duration |   整数  |    20   |        最小持续时间，以tick为单位       |
| max_amplifier |   整数  |   255   |              最大效果倍率              |
| min_amplifier |   整数  |    0    |              最小效果倍率              |

---

### ℹ️调试日志

输出调试信息到日志系统。

类型 ID: `oap:debug`

**字段解释：**

|     字段     |   类型  |  默认值  |                             描述                             |
|:------------:|:-------:|:-------:|:-----------------------------------------------------------:|
|     log      |  字符串  |  `null`  |      将要输出的文案                                         |
|      id      |  字符串  | "Minecraft" | 日志记录器的名称标识                                     |
| entity_info  |  布尔值  | `true`  | 是否记录实体详细信息                                         |
| as_warning   |  布尔值  | `false` | 是否以警告级别(WARN)而非信息级别(INFO)记录                   |

---

### ℹ️击飞实体

将实体向上击飞。

类型 ID: `oap:knock_up`

**字段解释：**

|        字段        |   类型   |  默认值  |                             描述                             |
|:------------------:|:--------:|:-------:|:-----------------------------------------------------------:|
|      velocity      |  浮点数  |  0.0    |    击飞的垂直速度，会被自动修正为非负数                       |
| affect_non_living |  布尔值  | `false` | 是否影响非生物实体（如掉落物）                                |

---

### ℹ️修改伤害吸收值

修改实体的伤害吸收值。

类型 ID: `oap:modify_absorption`

**字段解释：**

|   字段 |   类型   |  默认值 |                                         描述                                        |
|:------:|:-------:|:-------:|:----------------------------------------------------------------------------------:|
|  mode  |  字符串 |  `add`  |    运算方式，接受`add`、`set`、`scale`或`multiply`，未知参数不会进行修改               |
| amount |   整数  |    1    |                                  将要参与运算的数值                                  |

---

### ℹ️修改状态效果倍率

修改指定状态效果的倍率。

类型 ID: `oap:modify_effect_amplifier`

**字段解释：**

|      字段       |   类型  |  默认值  |                             描述                             |
|:---------------:|:-------:|:-------:|:-----------------------------------------------------------:|
|      effect     |  [标识符](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)  |  `null`  |                将要修改的状态效果ID                         |
|      mode       |  字符串  |  `add`  |  运算方式，接受`add`或`set`，未知参数不会修改效果倍率         |
|     amount      |   整数  |    1    |             将要参与计算的数值                              |
|   is_ambient    |  布尔值  | `false` |         修改状态效果是否来源于信标                          |
| show_particles  |  布尔值  | `true`  |         修改状态效果是否会产生粒子                          |
|   show_icon     |  布尔值  | `true`  |         修改状态效果是否会显示在GUI上                       |

---

### ℹ️修改状态效果时长

修改指定状态效果的时长.

类型 ID: `oap:modify_effect_duration`

>**⚠️注：**
>
>- 兼容无限时长状态效果，将被视为时长极长且只能被`set`修改。
>- 经过`mode`和`amount`计算后的时长如果为负数则修改时长为无限。

**字段解释：**

|      字段       |   类型  |  默认值  |                             描述                             |
|:---------------:|:-------:|:-------:|:-----------------------------------------------------------:|
|      effect     |  [标识符](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)  |  `null` |               将要修改的状态效果ID                          |
|      mode       |  字符串  |  `add`  | 运算方式，接受`add`、`set`、`scale`或`multiply`             |
|     amount      |  浮点数  |   0.0   |             将要参与计算的数值，以tick为单位                |
|   is_ambient    |  布尔值  | `false` |         修改状态效果是否来源于信标                          |
| show_particles  |  布尔值  | `true`  |         修改状态效果是否会产生粒子                          |
|   show_icon     |  布尔值  | `true`  |         修改状态效果是否会显示在GUI上                       |

---

### ℹ️修改起源

修改玩家在指定起源层上的起源，可以触发相关回调能力。

类型 ID: `oap:modify_origin`

**字段解释：**

|  字段  |   类型   |  默认值  |                  描述                 |
|:------:|:-------:|:-------:|:-------------------------------------:|
| layer  |  [标识符](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)  |   必选   |  将要修改的起源所在的起源层ID          |
| origin |  [标识符](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)  |   必选   |  将要修改的起源ID                     |

---

### ℹ️发送消息

在聊天框中发送消息。

类型 ID: `oap:say`

**字段解释：**

|     字段     |   类型  |      默认值      |                             描述                             |
|:------------:|:-------:|:---------------:|:-----------------------------------------------------------:|
|     text     |  [文本组件](https://origins.readthedocs.io/en/latest/types/data_types/text_component/) | "Hello World"  | 将要发送的内容                                               |
|  anonymous   |  布尔值  |     `false`     | 是否匿名发送                                                 |
|  broadcast   |  布尔值  |     `true`      | 是否广播给所有玩家                                           |

---

### ℹ️生成并驯服实体

生成并驯服指定实体，如果目标实体无法驯服则不会生成。

类型 ID: `oap:summon_tamed`

**字段解释：**

|     字段     |   类型  |  默认值  |                  描述                 |
|:------------:|:-------:|:-------:|:-------------------------------------:|
| entity_type  |  [标识符](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)  |  `null`  |         将要生成的可驯服实体          |

---

### ℹ️弹窗通知

发送指定样式的弹窗通知。

类型 ID: `oap:toast`

>**⚠️注：**
>
>- `advancement`: 进度样式，可自定义图标和进度类型。
>- `recipe`: 配方解锁，可自定义图标和配方类型。
>- `system`: 系统通知，无法自定义图标，可以自定义描述文案。

**字段解释：**

|        字段        |   类型   |  默认值  |                             描述                             |
|:------------------:|:--------:|:-------:|:-----------------------------------------------------------:|
|       title        |  [文本组件](https://origins.readthedocs.io/en/latest/types/data_types/text_component/) |  `null`  |       通知的标题文本                                        |
|    description     |  [文本组件](https://origins.readthedocs.io/en/latest/types/data_types/text_component/) |  `null`  |       通知的描述文本，该内容只会在`system`样式中显示。         |
|       icon         |  [物品堆叠](https://origins.readthedocs.io/en/latest/types/data_types/item_stack/) |  `null`  | 用于设置弹窗的图标  |
|    toast_type      |  字符串  | `system` | 通知类型：`advancement`、`recipe`、`system`                  |
| advancement_type   |  字符串  | `task`   | 当`toast_type`为`advancement`时，接受`task`、`challenge`或`goal` |
|    recipe_type     |  字符串  | `crafting` | 当toast_type为`recipe`时，接受`crafting`、`smelting`、`blasting`、`smoking`、`campfire_cooking`、`stonecutting`或`smithing` |

---

### ℹ️对指定方块的动作

对指定位置的方块执行动作。

类型 ID: `oap:to_block`

**字段解释：**

|        字段        |   类型   |      默认值      |                             描述                             |
|:------------------:|:--------:|:---------------:|:-----------------------------------------------------------:|
|      position      |  [向量](https://origins.readthedocs.io/en/latest/types/data_types/vector/)    | `(0, 0, 0)`     | 目标位置坐标，根据`mode`字段的不同有不同含义                   |
|        mode        |  字符串  |    `fixed`      |       `fixed`为固定世界坐标、`offset`为基于实体坐标偏移       |
|  block_condition  | [方块条件](https://origins.readthedocs.io/en/latest/types/block_condition_types/)  |     `null`      | 方块需要通过此条件检查才会执行动作                           |
|    block_action    | [方块动作](https://origins.readthedocs.io/en/latest/types/block_action_types/)  |     `null`      | 将要对指定方块执行的动作                                   |

### ℹ️切换倒计时能力状态

用于切换倒计时能力的活动状态。

类型 ID: `oap:toggle_countdown`

**字段解释：**

|        字段        |   类型   |  默认值  |                             描述                             |
|:------------------:|:--------:|:-------:|:-----------------------------------------------------------:|
|       power        |  [标识符](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)  |  `null`  |   需要操作的能力ID                                           |
|       powers       | [标识符](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)数组 |  `null`  |   需要操作的多个能力ID                                      |
|        mode        |  字符串  | `start`  | 将所有目标倒计时能力切换至指定状态，接受`start`、`restart`、`stop`或`toggle` |
| allow_toggle_restart |  布尔值  | `false`  | 当使用`toggle`模式时，是否允许自动重启已完成的倒计时          |

---

### ℹ️对其他玩家的动作

对服务器上其他玩家执行动作。

类型 ID: `oap:to_other_player`

**字段解释：**

|        字段        |   类型   |  默认值  |                             描述                             |
|:------------------:|:--------:|:-------:|:-----------------------------------------------------------:|
|   target_action    | [实体动作](https://origins.readthedocs.io/en/latest/types/entity_action_types/)  |  `null`  | 对符合条件的其他玩家执行的操作                                |
| target_condition   | [实体条件](https://origins.readthedocs.io/en/latest/types/entity_condition_types/)  |  `null`  | 过滤其他玩家的条件                                           |
|    self_action     | [实体动作](https://origins.readthedocs.io/en/latest/types/entity_action_types/)  |  `null`  | 对自身执行的操作                                             |
|  self_condition    | [实体条件](https://origins.readthedocs.io/en/latest/types/entity_condition_types/)  |  `null`  | 执行自身操作的条件                                           |
|  bientity_action   | [双实体动作](https://origins.readthedocs.io/en/latest/types/bientity_action_types/) |  `null`  | 对自身和其他玩家组合执行的操作                               |
| bientity_condition | [双实体条件](https://origins.readthedocs.io/en/latest/types/bientity_condition_types/) |  `null`  | 过滤自身和其他玩家组合的条件                                 |
|    max_target      |   整数   |    0    | 最多影响的目标玩家数量，0表示无限制                             |

---
