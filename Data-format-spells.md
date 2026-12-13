# Data format: Spells

## `spell`

| Field | Type | |
|---|---|---|
| `level` | integer | 0 for a cantrip, up to 9. |
| `school` | string | |
| `casting_time`, `range`, `components`, `duration` | string | As printed. |
| `concentration`, `ritual` | boolean | |
| `classes` | string[] | Classes whose spell list includes it. |
| `text` | string | |
| `attack` | optional | `melee` or `ranged`, for spell attacks. |
| `saves` | ability[], optional | Saving throws it calls for. |
| `damage_types` | string[], optional | |
| `conditions` | string[], optional | Conditions it can impose. |
| `heals` | boolean, optional | |
| `cantrip_damage` | dice, optional | A cantrip's damage at level 1, e.g. `1d10`. It gains a die at character levels 5, 11 and 17 (`2d10`, `3d10`, `4d10`). |
| `cantrip_damage_5`, `cantrip_damage_11`, `cantrip_damage_17` | dice, optional | For a cantrip that grows differently: its damage from that level. |

The sheet rolls the first dice expression in `text` when a spell has no `cantrip_damage`.

[← The data format](Data-format)
