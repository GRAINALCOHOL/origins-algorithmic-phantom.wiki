## Entity action types

### Apply Random Status Effect

Randomly select a specified number of status effects and apply them

Type ID: `oap:apply_random_status_effect`

#### Fields

|     Field     |   Type  | Default |              Description              |
|:-------------:|:-------:|:-------:|:-------------------------------------:|
|     amount    | Integer |    1    | The number of status effects to apply |
|  max_duration | Integer |   600   |       Maximum duration, in ticks      |
|  min_duration | Integer |    20   |       Minimum duration, in ticks      |
| max_amplifier | Integer |   255   |           Maximum amplifier           |
| min_amplifier | Integer |    0    |           Minimum amplifier           |

#### Example

```json

```

### Modify Absorption

Type ID: `oap:modify_absorption`

#### Fields

|  Field |  Type  | Default |                                              Description                                             |
|:------:|:------:|:-------:|:----------------------------------------------------------------------------------------------------:|
|  mode  | String |    1    | Operation mode, illegal parameters will not be modified. Accepts `add`, `set`, `scale` or `multiply` |
| amount |  Float |   600   |                                      The value to be calculated                                      |

#### Example

```jaon

```