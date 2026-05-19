# 🌐语言：| [English](https://github.com/GRAINALCOHOL/origins-algorithmic-phantom/wiki/Bientity-Condition-Types-(English)) | > 简体中文 < |

### ℹ️检查队友关系

检查两个实体是否为队友。

类型 ID: `oap:is_team_member`

>**⚠️注：**
>
>- 无额外字段，检查两个实体是否为队友。

---

### ℹ️检查是否友好

检查两个实体之间是否存在友好关系。

类型 ID: `oap:is_friendly`

>**⚠️注：**
>
>- 无额外字段，使用完整的 Minecraft 生物关系规则检查。
>- 涵盖天敌关系（如猫与兔子、狐狸与鸡）、宠物与主人、激怒状态、玩家与怪物等。
>- 未匹配敌对规则时默认返回友好。