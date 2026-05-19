# 🌐语言：| > English < | [简体中文](https://github.com/GRAINALCOHOL/origins-algorithmic-phantom/wiki/Entity-Condition-Types-(%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87)) |

### ℹ️ Game Day

Checks the current game day.

Type ID: `oap:game_day`

**Fields:**

| Field | Type | Default | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| comparison | [Comparison](https://origins.readthedocs.io/en/latest/types/data_types/comparison/) | *Required* | Yes | The comparison mode. |
| compare_to | Integer | 0 | Optional | The value to compare against. |

---

### ℹ️ Attack Cooldown

Checks the attack cooldown progress.

Type ID: `oap:attack_cooldown`

**Fields:**

| Field | Type | Default | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| comparison | [Comparison](https://origins.readthedocs.io/en/latest/types/data_types/comparison/) | *Required* | Yes | The comparison mode. |
| compare_to | Float | *Required* | Yes | The value to compare against (0~1). |

---

### ℹ️ Status Effect

Enhanced status effect detection with support for amplifier/duration ranges, multiple effects, and infinite duration compatibility.

Type ID: `oap:status_effect`

**Fields:**

| Field | Type | Default | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| effect | [Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/) | `null` | Optional | A single effect ID. |
| effects | Array of [Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/) | `null` | Optional | Multiple effect IDs. |
| min_amplifier | Integer | 0 | Optional | Minimum amplifier. |
| max_amplifier | Integer | 255 | Optional | Maximum amplifier. |
| min_duration | Integer | 20 | Optional | Minimum duration, in ticks. |
| max_duration | Integer | 600 | Optional | Maximum duration, in ticks. |
| check_all | Boolean | `false` | Optional | Whether all specified effects must be present. |
| require_all | Boolean | `false` | Optional | Whether all effects must match the condition. |

---

### ℹ️ Countdown Progress

Checks the progress of a countdown.

Type ID: `oap:countdown_progress`

**Fields:**

| Field | Type | Default | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| power | [Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/) | `null` | Optional | A single power ID. |
| powers | Array of [Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/) | `null` | Optional | Multiple power IDs. |
| comparison | [Comparison](https://origins.readthedocs.io/en/latest/types/data_types/comparison/) | *Required* | Yes | The comparison mode. |
| compare_to | Float | *Required* | Yes | The value to compare against (0~1). |
| check_all | Boolean | `false` | Optional | Whether all countdowns must match. |

---

### ℹ️ Countdown Is Active

Checks if a countdown is currently active.

Type ID: `oap:countdown_is_active`

**Fields:**

| Field | Type | Default | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| power | [Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/) | `null` | Optional | A single power ID. |
| powers | Array of [Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/) | `null` | Optional | Multiple power IDs. |
| check_all | Boolean | `false` | Optional | Whether all countdowns must match. |

---

### ℹ️ Countdown Is Finished

Checks if a countdown has finished.

Type ID: `oap:countdown_is_finished`

**Fields:**

| Field | Type | Default | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| power | [Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/) | `null` | Optional | A single power ID. |
| powers | Array of [Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/) | `null` | Optional | Multiple power IDs. |
| check_all | Boolean | `false` | Optional | Whether all countdowns must match. |

---

### ℹ️ Number of Players

Checks the number of players online.

Type ID: `oap:number_of_player`

**Fields:**

| Field | Type | Default | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| comparison | [Comparison](https://origins.readthedocs.io/en/latest/types/data_types/comparison/) | *Required* | Yes | The comparison mode. |
| compare_to | Integer | 1 | Optional | The value to compare against. |
| dimension | String | `any` | Optional | The dimension scope. Accepts `any` (all dimensions), `same` (same dimension), `other` (different dimension), or a specific dimension ID. |

---

### ℹ️ Light Level

Checks the light level at the entity's position.

Type ID: `oap:light_level`

**Fields:**

| Field | Type | Default | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| comparison | [Comparison](https://origins.readthedocs.io/en/latest/types/data_types/comparison/) | *Required* | Yes | The comparison mode. |
| compare_to | Integer | *Required* | Yes | The value to compare against (0-15). |
| light_type | String | `combined` | Optional | The type of light to check. Accepts `combined`, `block`, or `sky`. |

---

### ℹ️ Name

Checks the entity's name.

Type ID: `oap:name`

**Fields:**

| Field | Type | Default | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| name | String | `null` | Optional | A single name to match. |
| names | Array of String | `null` | Optional | Multiple names to match. |
| mode | String | `auto` | Optional | The matching mode. Accepts `auto` (automatic detection), `raw` (raw name string), `custom` (custom name), or `uuid` (UUID string). |
| use_regex | Boolean | `false` | Optional | Whether to use regex matching. |

---

### ℹ️ Is Friendly

Checks if the entity is a friendly mob.

Type ID: `oap:is_friendly`

**Fields:**

| Field | Type | Default | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| include_neutral | Boolean | `false` | Optional | Whether to consider neutral mobs (e.g., enderman, wolf) as friendly. |
| player_friendly | Boolean | `true` | Optional | Whether to treat players as friendly. |

---

### ℹ️ Random

A random condition with pity system support.

Type ID: `oap:random`

**Fields:**

| Field | Type | Default | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| chance | Float | 1.0 | Optional | The trigger probability. |
| at_max | Boolean | `false` | Optional | Whether to trigger pity exactly when reaching the maximum count. |
| allow_pity | Boolean | `false` | Optional | Whether to enable the pity system. |
| extra_pity_count | Integer | 0 | Optional | Additional pity counter value. |
| pool_id | String | `default_pool` | Optional | The random pool ID. |