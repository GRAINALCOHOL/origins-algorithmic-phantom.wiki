# 🌐语言：| > English < | [简体中文](https://github.com/GRAINALCOHOL/origins-algorithmic-phantom/wiki/Bientity-Condition-Types-(%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87)) |

### ℹ️ Is Team Member

Checks if two entities are on the same team.

Type ID: `oap:is_team_member`

> **⚠️ Note:**
>
> - No additional fields. Checks if the two entities are teammates.

---

### ℹ️ Is Friendly

Checks if two entities have a friendly relationship.

Type ID: `oap:is_friendly`

> **⚠️ Note:**
>
> - No additional fields. Uses the complete Minecraft mob relationship rules.
> - Covers predator-prey relationships (e.g., cat vs rabbit, fox vs chicken), pet-owner, anger state, player vs monster, etc.
> - Defaults to friendly if no hostility rules match.