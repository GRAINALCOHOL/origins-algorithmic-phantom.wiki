# 🌐语言：| [English](https://github.com/GRAINALCOHOL/origins-algorithmic-phantom/wiki/Power-Types-(English)) | > 简体中文 < |

### ℹ️倒计时系统

功能扩展的倒计时能力，支持结束操作、间隔操作和 HUD 渲染。

类型 ID: `oap:countdown`

>**⚠️注：**
>
>- 渲染方向与一般进度条相反（从右至左）。

**字段解释：**

|        字段        |   类型   |  默认值  |                             描述                             |
|:------------------:|:--------:|:-------:|:-----------------------------------------------------------:|
|     countdown      |   整数   |   200   |  倒计时总时长，以tick为单位                                  |
|   ending_action    |  [实体动作](https://origins.readthedocs.io/en/latest/types/entity_action_types/)  |  `null`  |  倒计时结束时触发的操作                                      |
| immediately_start  |  布尔值  | `true`  |  获得能力时是否立刻开始倒计时，若为`false`则需要通过`oap:toggle_countdown`手动启动 |
|  per_time_action   |  [实体动作](https://origins.readthedocs.io/en/latest/types/entity_action_types/)  |  `null`  |  每次间隔触发的操作                                         |
|  action_interval   |   整数   |   20    |  间隔操作的间隔，以tick为单位                                |
|     hud_render     |  [HUD渲染](https://origins.readthedocs.io/en/latest/types/data_types/hud_render/)  |  `null`  |  HUD 渲染配置                                               |

---

### ℹ️获得效果时触发

实体获得状态效果时触发指定操作。

类型 ID: `oap:action_on_effect_gained`

>**⚠️注：**
>
>- `effect` 和 `effects` 都为空时，任何效果获得都会触发。

**字段解释：**

|        字段        |   类型   |  默认值  |                             描述                             |
|:------------------:|:--------:|:-------:|:-----------------------------------------------------------:|
|   entity_action    |  [实体动作](https://origins.readthedocs.io/en/latest/types/entity_action_types/)  |   必选   |  触发的操作                                                 |
|       effect       |  [标识符](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)  |  `null`  |  单个效果ID                                                 |
|       effects      |  [标识符](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)[数组](https://origins.readthedocs.io/en/latest/types/data_types/array/)  |  `null`  |  多个效果ID                                                 |
|   include_update   |  布尔值  | `true`  |  效果升级是否也触发                                         |
|     check_all      |  布尔值  | `false` |  是否需要同时持有所有效果                                   |

---

### ℹ️修改进食速度

修改实体的进食速度。

类型 ID: `oap:modify_eating_speed`

**字段解释：**

|  字段  |   类型   |  默认值  |                             描述                             |
|:------:|:--------:|:-------:|:-----------------------------------------------------------:|
|  mode  |   字符串 | `scale` |  运算方式，接受`scale`或`multiply`                          |
| amount |   浮点数 |  1.0    |  将要参与运算的数值                                         |

---

### ℹ️修改饮用速度

修改实体的饮用速度。

类型 ID: `oap:modify_drinking_speed`

>**⚠️注：**
>
>- 与 `oap:modify_eating_speed` 结构完全一致。

**字段解释：**

|  字段  |   类型   |  默认值  |                             描述                             |
|:------:|:--------:|:-------:|:-----------------------------------------------------------:|
|  mode  |   字符串 | `scale` |  运算方式，接受`scale`或`multiply`                          |
| amount |   浮点数 |  1.0    |  将要参与运算的数值                                         |

---

### ℹ️修改怪物行为

修改怪物对能力持有者的行为。

类型 ID: `oap:modify_mob_behavior`

**字段解释：**

|        字段        |   类型   |  默认值  |                             描述                             |
|:------------------:|:--------:|:-------:|:-----------------------------------------------------------:|
|  entity_condition  |  [实体条件](https://origins.readthedocs.io/en/latest/types/entity_condition_types/)  |  `null`  |  仅匹配的怪物才会被修改                                     |
|     behavior       |   字符串 |   必选  |  行为模式                                                   |

**behavior 可选值：**
- `FRIENDLY` — 变为友好，无论如何都不会攻击能力持有者
- `PASSIVE` — 变为被动，不会主动攻击能力持有者

---

### ℹ️阻止饥饿消耗

阻止饥饿值消耗。

类型 ID: `oap:prevent_exhaustion`

>**⚠️注：**
>
>- 无额外字段，等效于饱和效果。

---

### ℹ️隐藏状态栏

隐藏玩家生命值/饥饿值显示。

类型 ID: `oap:hide_status_bars`

>**⚠️注：**
>
>- 无额外字段，隐藏玩家生命值/饥饿值显示。

---

### ℹ️死亡时触发

实体死亡时触发指定操作。

类型 ID: `oap:action_on_death`

>**⚠️注：**
>
>- `damage_condition` 中 `amount` 类型检查始终收到 0。

**字段解释：**

|        字段        |   类型   |  默认值  |                             描述                             |
|:------------------:|:--------:|:-------:|:-----------------------------------------------------------:|
|   entity_action    |  [实体动作](https://origins.readthedocs.io/en/latest/types/entity_action_types/)  |  `null`  |  死亡时触发的操作                                           |
| attacker_condition |  [实体条件](https://origins.readthedocs.io/en/latest/types/entity_condition_types/)  |  `null`  |  攻击者条件检查                                             |
|  damage_condition  |  [伤害条件](https://origins.readthedocs.io/en/latest/types/damage_condition_types/)  |  `null`  |  伤害来源条件检查                                           |

---

### ℹ️进度追踪

将进度准则完成度通过起源 HUD 进度条显示。

类型 ID: `oap:advancement_progress`

**字段解释：**

|     字段     |   类型   |  默认值  |                             描述                             |
|:------------:|:--------:|:-------:|:-----------------------------------------------------------:|
|  advancement |  [标识符](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)  |   必选   |  进度ID                                                     |
|  hud_render  |  [HUD渲染](https://origins.readthedocs.io/en/latest/types/data_types/hud_render/)  |  `null`  |  HUD 渲染配置                                               |
|  on_complete |  [实体动作](https://origins.readthedocs.io/en/latest/types/entity_action_types/)  |  `null`  |  进度完成时触发                                             |

---

### ℹ️轴向移动阻止

6个轴向独立控制，能力会同步给坐骑。

类型 ID: `oap:prevent_movement_axis`

**字段解释：**

|        字段        |   类型   |  默认值  |                             描述                             |
|:------------------:|:--------:|:-------:|:-----------------------------------------------------------:|
| prevent_positive_x |  布尔值  | `false` |  阻止 +X 方向移动                                           |
| prevent_negative_x |  布尔值  | `false` |  阻止 -X 方向移动                                           |
| prevent_positive_y |  布尔值  | `false` |  阻止 +Y 方向移动                                           |
| prevent_negative_y |  布尔值  | `false` |  阻止 -Y 方向移动                                           |
| prevent_positive_z |  布尔值  | `false` |  阻止 +Z 方向移动                                           |
| prevent_negative_z |  布尔值  | `false` |  阻止 -Z 方向移动                                           |

---

### ℹ️百分比伤害反弹

将一定百分比的伤害反弹给攻击者。

类型 ID: `oap:damage_reflection_percent`

**字段解释：**

|       字段       |   类型   |  默认值  |                             描述                             |
|:----------------:|:--------:|:-------:|:-----------------------------------------------------------:|
|       mode       |   字符串 | `scale` |  运算方式，接受`scale`或`multiply`                          |
|      amount      |   浮点数 |  1.0    |  将要参与运算的数值                                         |
|   check_source   |  布尔值  | `true`  |  是否检查伤害源是否允许反弹伤害，就像守卫者和远古守卫者那样  |
| random_addition  |   浮点数 |  0.0    |  生成的随机偏移量，范围为`[-x, x)` |

---

### ℹ️固定伤害反弹

将固定数值的伤害反弹给攻击者。

类型 ID: `oap:damage_reflection_flat`

**字段解释：**

|       字段       |   类型   |  默认值  |                             描述                             |
|:----------------:|:--------:|:-------:|:-----------------------------------------------------------:|
|       mode       |   字符串 |  `add`  |  运算方式，接受`add`、`scale`或`multiply`                   |
|      amount      |   浮点数 |  1.0    |  将要参与运算的数值                                         |
|   check_source   |  布尔值  | `true`  |  是否检查伤害源是否允许反弹伤害，就像守卫者和远古守卫者那样  |
| random_addition  |   浮点数 |  0.0    |  生成的随机偏移量，范围为`[-x, x)` |

---

### ℹ️吸收量变化触发

实体的伤害吸收值发生变化时触发指定操作。

类型 ID: `oap:action_on_absorption_change`

**字段解释：**

|       字段       |   类型   |  默认值  |                             描述                             |
|:----------------:|:--------:|:-------:|:-----------------------------------------------------------:|
|  increase_action |  [实体动作](https://origins.readthedocs.io/en/latest/types/entity_action_types/)  |  `null`  |  吸收量增加时触发                                           |
|  decrease_action |  [实体动作](https://origins.readthedocs.io/en/latest/types/entity_action_types/)  |  `null`  |  吸收量减少时触发                                           |