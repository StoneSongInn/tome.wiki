# Data format: Species and backgrounds

## `species`, `species_variant` and `species_trait`

| `species` field | Type | |
|---|---|---|
| `size` | string | `small`, `medium`, or `small or medium` (the player chooses). |
| `speed` | integer | Feet. |
| `darkvision` | integer, optional | Feet. |
| `creature_type` | string | E.g. "humanoid". |
| `languages` | string[], optional | Languages every member of the species knows, beyond those every character picks. |
| `skill_count` | integer, optional | Skills of the player's choice the species gives, 1 to 18 (the Human's Skillful: 1). |
| `feat_category` | optional | A feat of this category the player chooses: `origin`, `general`, `fighting_style` or `epic_boon` (the Human's Versatile: `origin`). |
| `text` | string | |

A `species_variant` is a lineage, legacy or ancestry: `species` (the species' name) and `text`, the traits it adds or replaces.

A `species_trait` gives a trait of the species [limited uses](Data-format-classes#limited-uses): `name` (the trait, as the species' or a lineage's text names it), `species`, an optional `level` (the character level it starts at, 1–20; Large Form: 5), and the uses fields. Only traits with uses need a record; the species' `text` still describes them. A species can have several.

```json
{"kind":"species_trait","name":"Breath Weapon","species":"Dragonborn","uses_proficiency":true,"uses_reset":"long"}
{"kind":"species_trait","name":"Large Form","species":"Goliath","level":5,"uses":{"5":1},"uses_reset":"long"}
```

## `background`

| Field | Type | |
|---|---|---|
| `ability_scores` | ability[3] | The three abilities it can increase. |
| `feat` | string | The origin feat, as printed: "Magic Initiate (Cleric)". Tome links it to the feat whose name the text starts with. |
| `skills` | string[] | |
| `tools` | string[] | |
| `languages` | string[], optional | Languages the background gives. |
| `text` | string | |

A class's or background's starting equipment is written as `starting_equipment` records.

[← The data format](Data-format)
