# Data format: Feats and optional features

## `feat` and `optional_feature`

| `feat` field | Type | |
|---|---|---|
| `category` | string | `origin`, `general`, `fighting_style` or `epic_boon`. |
| `repeatable` | boolean, optional | |
| `prerequisite` | string, optional | As printed. |
| `ability_increase` | string, optional | As printed, e.g. "Increase your Strength or Dexterity by 1". |
| `proficiency_choices` | integer, optional | Skill or tool proficiencies of the player's choice, 1–10 (Skilled: 3). |
| `spell_cantrips` | integer, optional | Cantrips the feat grants, 1 to 10. |
| `spell_count` | integer, optional | Leveled spells it grants, 1 to 10. Needs `spell_level`. |
| `spell_level` | integer, optional | The level of those spells, 1 to 9. |
| `spell_lists` | string[], optional | The classes whose spell lists its spells come from; the player chooses one. |
| `spell_abilities` | ability[], optional | The abilities its spells can be cast with; the player chooses one. |
| `spells_always_prepared` | boolean, optional | `true` when its spells are always prepared. |
| `spell_free_cast` | optional | `long` or `short`: each of its spells can be cast once without a spell slot, regained on that rest. |
| `text` | string | |

A feat that gives skill or tool proficiencies of the player's choice says how many in `proficiency_choices` (Skilled: 3). Any skill, or any item of type artisan's tools, gaming set, instrument or tool, can be chosen.

A feat that grants spells gives `spell_lists`, `spell_abilities` and `spell_cantrips` or `spell_count` (with `spell_level`). Where a background names the feat with its list chosen, as "Magic Initiate (Cleric)", the list in brackets is the choice.

```json
{"kind": "feat", "name": "Ember Spark", "category": "origin", "spell_cantrips": 1, "spell_count": 1, "spell_level": 1, "spell_lists": ["Lampwarden"], "spell_abilities": ["wis", "cha"], "spell_free_cast": "long", "text": "..."}
```

An `optional_feature` is a class option chosen from a list, such as an Eldritch Invocation or a Metamagic option: `feature_type` (e.g. "Eldritch Invocation"), an optional `prerequisite`, and `text`.

[← The data format](Data-format)
