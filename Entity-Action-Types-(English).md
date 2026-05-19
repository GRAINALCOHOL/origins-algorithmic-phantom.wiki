# **🌐Language : | >English< | [简体中文](https://github.com/GRAINALCOHOL/origins-algorithmic-phantom/wiki/Entity-Action-Tyeps-(%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87)) |**

### ℹ️Apply Random Status Effect

Randomly select a specified number of status effects and apply them.

Type ID: `oap:apply_random_status_effect`

**Fields:**

|     Field     |   Type  | Default |              Description              |
|:-------------:|:-------:|:-------:|:-------------------------------------:|
|     amount    | Integer |    1    | The number of status effects to apply |
|  max_duration | Integer |   600   |       Maximum duration, in ticks      |
|  min_duration | Integer |    20   |       Minimum duration, in ticks      |
| max_amplifier | Integer |   255   |           Maximum amplifier           |
| min_amplifier | Integer |    0    |           Minimum amplifier           |

---

### ℹ️ Debug Log

Output debug information to the logging system.

Type ID: `oap:debug`

**Fields:**

| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| log | String | `null` | The text message to output. |
| id | String | "Minecraft" | The name identifier for the logger. |
| entity_info | Boolean | `true` | Whether to log detailed entity information. |
| as_warning | Boolean | `false` | Whether to log at the WARN level instead of the INFO level. |

---

### ℹ️ Knock Up Entity

Knocks an entity upwards.

Type ID: `oap:knock_up`

**Fields:**

| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| velocity | Float | 0.0 | The vertical velocity for the knock-up. Will be automatically corrected to a non-negative value. |
| affect_non_living | Boolean | `false` | Whether to affect non-living entities (e.g., items). |

---

### ℹ️Modify Absorption

Modifies the amount of damage absorbed by an entity.

Type ID: `oap:modify_absorption`

**Fields:**

|  Field |  Type  | Default |                                              Description                                             |
|:------:|:------:|:-------:|:----------------------------------------------------------------------------------------------------:|
|  mode  | String |  `add`  | Operation mode, unknown parameters will not be modified. Accepts `add`, `set`, `scale` or `multiply` |
| amount |  Float |    1    |                                      The value to be calculated                                      |

---

### ℹ️ Modify Effect Amplifier

Modifies the amplifier of a specified status effect.

Type ID: `oap:modify_effect_amplifier`

**Fields:**

| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| effect | [Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/) | `null` | The ID of the status effect to modify. |
| mode | String | `add` | The operation mode. Accepts `add` or `set`. Unknown parameters will not modify the effect amplifier. |
| amount | Integer | 1 | The value to be used in the calculation. |
| is_ambient | Boolean | `false` | Modifies whether the status effect is ambient (originates from a beacon). |
| show_particles | Boolean | `true` | Modifies whether the status effect produces particles. |
| show_icon | Boolean | `true` | Modifies whether the status effect icon is shown in the GUI. |

---

### ℹ️ Modify Effect Duration

Modifies the duration of a specified status effect.

Type ID: `oap:modify_effect_duration`

> **⚠️ Note:**
>
> - Compatible with infinite-duration status effects, which are treated as having an extremely long duration and can only be modified by `set`.
> - If the calculated duration after applying the `mode` and `amount` is negative, it will be set to infinite.

**Fields:**

| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| effect | [Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/) | `null` | The ID of the status effect to modify. |
| mode | String | `add` | The operation mode. Accepts `add`, `set`, `scale`, or `multiply`. |
| amount | Float | 0.0 | The value to be used in the calculation, in ticks. |
| is_ambient | Boolean | `false` | Modifies whether the status effect is ambient (originates from a beacon). |
| show_particles | Boolean | `true` | Modifies whether the status effect produces particles. |
| show_icon | Boolean | `true` | Modifies whether the status effect icon is shown in the GUI. |

---

### ℹ️ Modify Origin

Modifies a player's origin on a specified origin layer. Can trigger related callback powers.

Type ID: `oap:modify_origin`

**Fields:**

| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| layer | [Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/) | *Required* | The ID of the origin layer to modify. |
| origin | [Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/) | *Required* | The ID of the origin to change to. |

---

### ℹ️ Send Message

Sends a message in the chat.

Type ID: `oap:say`

**Fields:**

| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| text | [Text Component](https://origins.readthedocs.io/en/latest/types/data_types/text_component/) | "Hello World" | The content to be sent. |
| anonymous | Boolean | `false` | Whether to send the message anonymously. |
| broadcast | Boolean | `true` | Whether to broadcast to all players. |

---

### ℹ️ Summon and Tame Entity

Summons and tames the specified entity. If the target entity cannot be tamed, it will not be summoned.

Type ID: `oap:summon_tamed`

**Fields:**

| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| entity_type | [Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/) | `null` | The type of tamable entity to summon. |

---

### ℹ️ Toast Notification

Sends a toast notification of the specified style.

Type ID: `oap:toast`

> **⚠️ Note:**
>
> - `advancement`: Advancement style. Allows custom icon and advancement type.
> - `recipe`: Recipe unlock style. Allows custom icon and recipe type.
> - `system`: System notification style. Does not allow a custom icon, but allows custom description text.

**Fields:**

| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| title | [Text Component](https://origins.readthedocs.io/en/latest/types/data_types/text_component/) | `null` | The title text of the notification. |
| description | [Text Component](https://origins.readthedocs.io/en/latest/types/data_types/text_component/) | `null` | The description text of the notification. This content is only displayed in the `system` style. |
| icon | [Item Stack](https://origins.readthedocs.io/en/latest/types/data_types/item_stack/) | `null` | Used to set the icon for the toast. |
| toast_type | String | `system` | The type of notification: `advancement`, `recipe`, or `system`. |
| advancement_type | String | `task` | When `toast_type` is `advancement`, accepts `task`, `challenge`, or `goal`. |
| recipe_type | String | `crafting` | When `toast_type` is `recipe`, accepts `crafting`, `smelting`, `blasting`, `smoking`, `campfire_cooking`, `stonecutting`, or `smithing`. |

---

### ℹ️ Action on Specified Block

Performs an action on a block at a specified location.

Type ID: `oap:to_block`

**Fields:**

| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| position | [Vector](https://origins.readthedocs.io/en/latest/types/data_types/vector/) | `(0, 0, 0)` | The target position coordinates. Meaning varies depending on the `mode` field. |
| mode | String | `fixed` | `fixed` for absolute world coordinates, `offset` for offset from the entity's coordinates. |
| block_condition | [Block Condition](https://origins.readthedocs.io/en/latest/types/block_condition_types/) | `null` | The block must pass this condition check for the action to be executed. |
| block_action | [Block Action](https://origins.readthedocs.io/en/latest/types/block_action_types/) | `null` | The action to be performed on the specified block. |

---

### ℹ️ Toggle Countdown Power State

Used to toggle the active state of countdown powers.

Type ID: `oap:toggle_countdown`

**Fields:**

| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| power | [Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/) | `null` | The ID of the power to operate on. |
| powers | [Array](https://origins.readthedocs.io/en/latest/types/data_types/array/) of [Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/) | `null` | The IDs of multiple powers to operate on. |
| mode | String | `start` | Switches all target countdown powers to the specified state. Accepts `start`, `restart`, `stop`, or `toggle`. |
| allow_toggle_restart | Boolean | `false` | When using `toggle` mode, whether to allow automatically restarting completed countdowns. |

---

### ℹ️ Action on Other Players

Performs an action on other players on the server.

Type ID: `oap:to_other_player`

**Fields:**

| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| target_action | [Entity Action](https://origins.readthedocs.io/en/latest/types/entity_action_types/) | `null` | The action to execute on other players. |
| target_condition | [Entity Condition](https://origins.readthedocs.io/en/latest/types/entity_condition_types/) | `null` | If specified, the target action will only be executed on other players that pass this check. |
| self_action | [Entity Action](https://origins.readthedocs.io/en/latest/types/entity_action_types/) | `null` | The action to execute on self. |
| self_condition | [Entity Condition](https://origins.readthedocs.io/en/latest/types/entity_condition_types/) | `null` | If specified, the self action will only be executed when self passes this check. |
| bientity_action | [Bientity Action](https://origins.readthedocs.io/en/latest/types/bientity_action_types/) | `null` | The bientity action to execute on the combination of self and target players. |
| bientity_condition | [Bientity Condition](https://origins.readthedocs.io/en/latest/types/bientity_condition_types/) | `null` | If specified, the bientity action will only be executed when the combination of self and target players meets this bientity condition. |
| max_target | Integer | 0 | The maximum number of target players to affect. 0 means unlimited. |