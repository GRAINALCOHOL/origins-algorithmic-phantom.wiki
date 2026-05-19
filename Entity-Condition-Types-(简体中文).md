# 🌐语言：| [English](https://github.com/GRAINALCOHOL/origins-algorithmic-phantom/wiki/Entity-Condition-Types-(English)) | > 简体中文 < |

### ℹ️检查游戏天数

检查当前游戏天数。

类型 ID: `oap:game_day`

**字段解释：**

|  字段  |   类型   |  默认值  |                             描述                             |
|:------:|:--------:|:-------:|:-----------------------------------------------------------:|
| comparison | [比较方式](https://origins.readthedocs.io/en/latest/types/data_types/comparison/) |   必选   |  比较方式                                                   |
| compare_to |   整数   |    0    |  比较值                                                     |

---

### ℹ️检查攻击冷却进度

检查攻击冷却进度。

类型 ID: `oap:attack_cooldown`

**字段解释：**

|  字段  |   类型   |  默认值  |                             描述                             |
|:------:|:--------:|:-------:|:-----------------------------------------------------------:|
| comparison | [比较方式](https://origins.readthedocs.io/en/latest/types/data_types/comparison/) |   必选   |  比较方式                                                   |
| compare_to |   浮点数 |   必选   |  比较值（0~1）                                              |

---

### ℹ️增强状态效果检查

支持等级/时长范围、多状态效果匹配、兼容无限状态效果。

类型 ID: `oap:status_effect`

**字段解释：**

|       字段       |   类型   |  默认值  |                             描述                             |
|:----------------:|:--------:|:-------:|:-----------------------------------------------------------:|
|      effect      |  [标识符](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)  |  `null`  |  单个状态效果ID                                                 |
|      effects     |  [标识符](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)[数组](https://origins.readthedocs.io/en/latest/types/data_types/array/)  |  `null`  |  多个状态效果ID                                                 |
|  min_amplifier   |   整数   |    0    |  最小等级                                                   |
|  max_amplifier   |   整数   |   255   |  最大等级                                                   |
|   min_duration   |   整数   |   20    |  最小时长                                                   |
|   max_duration   |   整数   |   600   |  最大时长                                                   |
|     check_all    |  布尔值  | `false` |  是否需要同时持有所有状态效果                                   |
|   require_all    |  布尔值  | `false` |  是否要求所有状态效果都匹配                                     |

---

### ℹ️检查倒计时进度

检查倒计时能力的进度。

类型 ID: `oap:countdown_progress`

**字段解释：**

|        字段        |   类型   |  默认值  |                             描述                             |
|:------------------:|:--------:|:-------:|:-----------------------------------------------------------:|
|       power        |  [标识符](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)  |  `null`  |  单个能力ID                                                 |
|       powers       |  [标识符](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)[数组](https://origins.readthedocs.io/en/latest/types/data_types/array/)  |  `null`  |  多个能力ID                                                 |
|     comparison     | [比较方式](https://origins.readthedocs.io/en/latest/types/data_types/comparison/) |   必选   |  比较方式                                                   |
|    compare_to      |   浮点数 |   必选   |  比较值（0~1）                                              |
|     check_all      |  布尔值  | `false` |  是否需要所有倒计时都匹配                                   |

---

### ℹ️检查倒计时是否活动

检查倒计时是否处于活动状态。

类型 ID: `oap:countdown_is_active`

**字段解释：**

|        字段        |   类型   |  默认值  |                             描述                             |
|:------------------:|:--------:|:-------:|:-----------------------------------------------------------:|
|       power        |  [标识符](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)  |  `null`  |  单个能力ID                                                 |
|       powers       |  [标识符](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)[数组](https://origins.readthedocs.io/en/latest/types/data_types/array/)  |  `null`  |  多个能力ID                                                 |
|     check_all      |  布尔值  | `false` |  是否需要所有倒计时都匹配                                   |

---

### ℹ️检查倒计时是否完成

检查倒计时是否已完成。

类型 ID: `oap:countdown_is_finished`

**字段解释：**

|        字段        |   类型   |  默认值  |                             描述                             |
|:------------------:|:--------:|:-------:|:-----------------------------------------------------------:|
|       power        |  [标识符](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)  |  `null`  |  单个能力ID                                                 |
|       powers       |  [标识符](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)[数组](https://origins.readthedocs.io/en/latest/types/data_types/array/)  |  `null`  |  多个能力ID                                                 |
|     check_all      |  布尔值  | `false` |  是否需要所有倒计时都匹配                                   |

---

### ℹ️检查玩家数量

检查在线玩家数量。

类型 ID: `oap:number_of_player`

**字段解释：**

|        字段        |   类型   |  默认值  |                             描述                             |
|:------------------:|:--------:|:-------:|:-----------------------------------------------------------:|
|     comparison     | [比较方式](https://origins.readthedocs.io/en/latest/types/data_types/comparison/) |   必选   |  比较方式                                                   |
|    compare_to      |   整数   |    1    |  比较值                                                     |
|     dimension      |   字符串 |  `any`  |  维度范围，接受`any`（所有维度）、`same`（相同维度）、`other`（不同维度）或指定维度ID |

---

### ℹ️检查光照等级

检查实体位置的光照等级。

类型 ID: `oap:light_level`

**字段解释：**

|        字段        |   类型   |  默认值  |                             描述                             |
|:------------------:|:--------:|:-------:|:-----------------------------------------------------------:|
|     comparison     | [比较方式](https://origins.readthedocs.io/en/latest/types/data_types/comparison/) |   必选   |  比较方式                                                   |
|    compare_to      |   整数   |   必选   |  比较值（0-15）                                             |
|     light_type     |   字符串 | `combined` |  光照类型，接受`combined`（综合光照等级）、`block`（方块光照等级）或`sky`（天空光照等级） |

---

### ℹ️检查实体名称

检查实体的名称。

类型 ID: `oap:name`

**字段解释：**

|    字段    |   类型   |  默认值  |                             描述                             |
|:----------:|:--------:|:-------:|:-----------------------------------------------------------:|
|    name    |   字符串 |  `null`  |  单个名称                                                   |
|   names    |   字符串[数组](https://origins.readthedocs.io/en/latest/types/data_types/array/) |  `null`  |  多个名称                                                   |
|    mode    |   字符串 |  `auto`  |  匹配模式，接受`auto`（自动检查名称类型）、`raw`（原始名称字符串）、`custom`（自定义名称）或`uuid`（UUID字符串） |
| use_regex  |  布尔值  | `false` |  是否使用正则表达式                                         |

---

### ℹ️检查是否友好生物

检查实体是否为友好生物。

类型 ID: `oap:is_friendly`

**字段解释：**

|       字段       |   类型   |  默认值  |                             描述                             |
|:----------------:|:--------:|:-------:|:-----------------------------------------------------------:|
| include_neutral  |  布尔值  | `false` |  是否将中立生物（如末影人、狼）视为友好                     |
| player_friendly  |  布尔值  | `true`  |  是否将玩家视为友好                                         |

---

### ℹ️随机条件

带保底系统的随机条件。

类型 ID: `oap:random`

**字段解释：**

|       字段       |   类型   |  默认值  |                             描述                             |
|:----------------:|:--------:|:-------:|:-----------------------------------------------------------:|
|      chance      |   浮点数 |  1.0    |  触发概率                                                   |
|     at_max       |  布尔值  | `false` |  是否使保底的触发位置在恰好抵达最大值时                      |
|    allow_pity    |  布尔值  | `false` |  是否启用保底                                               |
| extra_pity_count |   整数   |    0    |  额外保底计数                                               |
|     pool_id      |   字符串 | `default_pool` |  随机池ID |