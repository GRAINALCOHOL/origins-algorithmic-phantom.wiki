# 🌐Language: | > English < | [简体中文](https://github.com/GRAINALCOHOL/origins-algorithmic-phantom/wiki/Power-Types-(%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87)) |

### ℹ️ Countdown

An extended countdown power that supports ending actions, interval actions, and HUD rendering.

Type ID: `oap:countdown`

> **⚠️ Note:**
>
> - The rendering direction is opposite to the general progress bar (from right to left).

**Fields:**

| Field | Type | Default | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| countdown | Integer | 200 | Optional | Total countdown duration, in ticks. |
| ending_action | [Entity Action](https://origins.readthedocs.io/en/latest/types/entity_action_types/) | `null` | Optional | The action to trigger when the countdown ends. |
| immediately_start | Boolean | `true` | Optional | Whether to start the countdown immediately when the power is granted. If `false`, must be started manually via `oap:toggle_countdown`. |
| per_time_action | [Entity Action](https://origins.readthedocs.io/en/latest/types/entity_action_types/) | `null` | Optional | The action to trigger at each interval. |
| action_interval | Integer | 20 | Optional | The interval for the interval action, in ticks. |
| hud_render | [Hud Render](https://origins.readthedocs.io/en/latest/types/data_types/hud_render/) | `null` | Optional | HUD rendering configuration. |

---

### ℹ️ Action on Effect Gained

Triggers a specified action when an entity gains a status effect.

Type ID: `oap:action_on_effect_gained`

> **⚠️ Note:**
>
> - If both `effect` and `effects` are empty, the action will trigger for any effect gained.

**Fields:**

| Field | Type | Default | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| entity_action | [Entity Action](https://origins.readthedocs.io/en/latest/types/entity_action_types/) | *Required* | Yes | The action to execute. |
| effect | [Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/) | `null` | Optional | A single effect ID. |
| effects | Array of [Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/) | `null` | Optional | Multiple effect IDs. |
| include_update | Boolean | `true` | Optional | Whether to trigger when an effect is upgraded. |
| check_all | Boolean | `false` | Optional | Whether all specified effects must be present. |

---

### ℹ️ Modify Eating Speed

Modifies the eating speed of the entity.

Type ID: `oap:modify_eating_speed`

**Fields:**

| Field | Type | Default | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| mode | String | `scale` | Optional | The operation mode. Accepts `scale` or `multiply`. |
| amount | Float | 1.0 | Optional | The value to be used in the calculation. |

---

### ℹ️ Modify Drinking Speed

Modifies the drinking speed of the entity.

Type ID: `oap:modify_drinking_speed`

> **⚠️ Note:**
>
> - Has the same structure as `oap:modify_eating_speed`.

**Fields:**

| Field | Type | Default | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| mode | String | `scale` | Optional | The operation mode. Accepts `scale` or `multiply`. |
| amount | Float | 1.0 | Optional | The value to be used in the calculation. |

---

### ℹ️ Modify Mob Behavior

Modifies mob behavior towards the power holder.

Type ID: `oap:modify_mob_behavior`

**Fields:**

| Field | Type | Default | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| entity_condition | [Entity Condition](https://origins.readthedocs.io/en/latest/types/entity_condition_types/) | `null` | Optional | Only mobs passing this condition will be modified. |
| behavior | String | *Required* | Yes | The behavior mode. |

**Behavior Options:**
- `FRIENDLY` — Becomes friendly, will never attack the power holder.
- `PASSIVE` — Becomes passive, will not actively attack the power holder.

---

### ℹ️ Prevent Exhaustion

Prevents hunger exhaustion.

Type ID: `oap:prevent_exhaustion`

> **⚠️ Note:**
>
> - No additional fields. Equivalent to the saturation effect.

---

### ℹ️ Hide Status Bars

Hides the player's health and hunger bars.

Type ID: `oap:hide_status_bars`

> **⚠️ Note:**
>
> - No additional fields. Hides the player's health/hunger display.

---

### ℹ️ Action on Death

Triggers a specified action when the entity dies.

Type ID: `oap:action_on_death`

> **⚠️ Note:**
>
> - In `damage_condition`, the `amount` type check always receives 0.

**Fields:**

| Field | Type | Default | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| entity_action | [Entity Action](https://origins.readthedocs.io/en/latest/types/entity_action_types/) | `null` | Optional | The action to trigger on death. |
| attacker_condition | [Entity Condition](https://origins.readthedocs.io/en/latest/types/entity_condition_types/) | `null` | Optional | Condition check for the attacker. |
| damage_condition | [Damage Condition](https://origins.readthedocs.io/en/latest/types/damage_condition_types/) | `null` | Optional | Condition check for the damage source. |

---

### ℹ️ Advancement Progress

Tracks advancement progress and displays it through the Origins HUD progress bar.

Type ID: `oap:advancement_progress`

**Fields:**

| Field | Type | Default | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| advancement | [Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/) | *Required* | Yes | The advancement ID. |
| hud_render | [Hud Render](https://origins.readthedocs.io/en/latest/types/data_types/hud_render/) | `null` | Optional | HUD rendering configuration. |
| on_complete | [Entity Action](https://origins.readthedocs.io/en/latest/types/entity_action_types/) | `null` | Optional | The action to trigger when the advancement is completed. |

---

### ℹ️ Prevent Movement Axis

Prevents movement along specific axes. The power synchronizes with mounts.

Type ID: `oap:prevent_movement_axis`

**Fields:**

| Field | Type | Default | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| prevent_positive_x | Boolean | `false` | Optional | Prevent movement in the +X direction. |
| prevent_negative_x | Boolean | `false` | Optional | Prevent movement in the -X direction. |
| prevent_positive_y | Boolean | `false` | Optional | Prevent movement in the +Y direction. |
| prevent_negative_y | Boolean | `false` | Optional | Prevent movement in the -Y direction. |
| prevent_positive_z | Boolean | `false` | Optional | Prevent movement in the +Z direction. |
| prevent_negative_z | Boolean | `false` | Optional | Prevent movement in the -Z direction. |

---

### ℹ️ Damage Reflection (Percent)

Reflects a percentage of damage back to the attacker.

Type ID: `oap:damage_reflection_percent`

**Fields:**

| Field | Type | Default | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| mode | String | `scale` | Optional | The operation mode. Accepts `scale` or `multiply`. |
| amount | Float | 1.0 | Optional | The value to be used in the calculation. |
| check_source | Boolean | `true` | Optional | Whether to check if the damage source allows reflection, similar to Guardian and Elder Guardian thorns. |
| random_addition | Float | 0.0 | Optional | The generated random offset, ranging from `[-x, x)`. |

---

### ℹ️ Damage Reflection (Flat)

Reflects a flat amount of damage back to the attacker.

Type ID: `oap:damage_reflection_flat`

**Fields:**

| Field | Type | Default | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| mode | String | `add` | Optional | The operation mode. Accepts `add`, `scale` or `multiply`. |
| amount | Float | 1.0 | Optional | The value to be used in the calculation. |
| check_source | Boolean | `true` | Optional | Whether to check if the damage source allows reflection, similar to Guardian and Elder Guardian thorns. |
| random_addition | Float | 0.0 | Optional | The generated random offset, ranging from `[-x, x)`. |

---

### ℹ️ Action on Absorption Change

Triggers a specified action when the entity's absorption amount changes.

Type ID: `oap:action_on_absorption_change`

**Fields:**

| Field | Type | Default | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| increase_action | [Entity Action](https://origins.readthedocs.io/en/latest/types/entity_action_types/) | `null` | Optional | The action to trigger when absorption increases. |
| decrease_action | [Entity Action](https://origins.readthedocs.io/en/latest/types/entity_action_types/) | `null` | Optional | The action to trigger when absorption decreases. |