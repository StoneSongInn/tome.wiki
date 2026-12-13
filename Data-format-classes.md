# Data format: Classes

## `class`

| Field | Type | |
|---|---|---|
| `hit_die` | integer | 4 to 20 (normally 6, 8, 10 or 12). |
| `saves` | ability[] | Saving throw proficiencies. |
| `spellcasting_ability` | ability, optional | |
| `caster_progression` | optional | `full`, `half` (rounded up, from level 1), `third` or `pact`. |
| `subclass_title` | string | E.g. "Paladin Subclass". |
| `armor_training` | string[] | `light`, `medium`, `heavy`, `shield`. |
| `weapon_proficiencies` | string[] | `simple`, `martial`, or weapon names. |
| `tool_proficiencies` | string[] | |
| `skill_count` | integer, optional | How many skills a character picks, 1 to 18. |
| `skill_options` | string[], optional | The skills to pick from. Leave it out for a choice of any skill. |
| `primary_abilities` | ability[], optional | Multiclassing into or out of the class needs 13 or more in each of these. |
| `primary_either` | boolean, optional | `true` when one of `primary_abilities` is enough (Fighter: Strength or Dexterity). |
| `multiclass_armor` | string[], optional | The armor training a character gets when this is a later class: `light`, `medium`, `heavy`, `shield`. |
| `multiclass_weapons` | string[], optional | Its weapon proficiencies: `simple`, `martial`, or weapon names. |
| `multiclass_tools` | string[], optional | Its tool proficiencies. |
| `multiclass_skill_count` | integer, optional | How many of `skill_options` it gives, 1 to 18. |
| `text` | string, optional | |

The class's table (slots, cantrips, prepared spells, masteries and feats by level) is written as `class_level` records.

## `class_level`

One row of a class's table. It has no `name`: its `class` and `level` say which row it is.

| Field | Type | |
|---|---|---|
| `class` | string | The class. |
| `level` | integer | 1 to 20. |
| `cantrips` | integer, optional | Cantrips known. |
| `prepared_spells` | integer, optional | Spells prepared. |
| `slots_1` … `slots_9` | integer, optional | Spell slots of each spell level. Pact casters give their slots at their slot level. |
| `weapon_masteries` | integer, optional | Weapons the character can master. |
| `feat` | optional | A feat the class grants at this level: `origin`, `general`, `fighting_style` or `epic_boon`. |

Each number holds from its row until a later row changes it, so a row gives only what changes at that level.

A pact caster (`caster_progression: "pact"`) gives its slots at their slot level, all at one level. When they move up, the row sets the old level to 0. The lint reports a level with slots at two levels. The SRD Warlock's first rows:

```json
{"kind":"class_level","class":"Warlock","level":1,"slots_1":1}
{"kind":"class_level","class":"Warlock","level":2,"slots_1":2}
{"kind":"class_level","class":"Warlock","level":3,"slots_1":0,"slots_2":2}
```

Without slots in the data, the sheet and character creation use the SRD Warlock's table, and the sheet's slot explanation says so.

A value holds from its level until a later level changes it, so only the levels where something changes need a record. `feat` counts at its own level only.

```json
{"kind": "class_level", "class": "Lampwarden", "level": 1, "cantrips": 2, "prepared_spells": 2, "slots_1": 2}
{"kind": "class_level", "class": "Lampwarden", "level": 3, "prepared_spells": 4, "slots_1": 3}
{"kind": "class_level", "class": "Lampwarden", "level": 4, "feat": "general"}
```

## `subclass`

| Field | Type | |
|---|---|---|
| `class` | string | The class's name. |
| `short_name` | string, optional | How the sheet refers to it, e.g. "Devotion" for "Oath of Devotion". Defaults to `name`. |
| `caster_progression` | optional | As for classes, for subclasses that add spellcasting. |
| `spellcasting_ability` | ability, optional | |
| `text` | string, optional | |

## `class_feature`

| Field | Type | |
|---|---|---|
| `class` | string | |
| `subclass` | string, optional | The subclass's `short_name`. Leave it out for features of the class itself. |
| `level` | integer | 1–20. |
| `raises` | string[], optional | Ability scores the feature raises: `str`, `dex`, `con`, `int`, `wis`, `cha`. |
| `raise_by` | integer, optional | How much each goes up, 1–10. |
| `raise_max` | integer, optional | The most the feature can raise them to, 1–30. A score already at or above it stays. |
| `speed_bonus` | object, optional | Speed in feet by class level: `{"2": 10, "6": 15}` is +10 ft from level 2 and +15 ft from level 6. |
| `speed_unless` | optional, with `speed_bonus` | What stops the speed bonus: `heavy_armor`, `armor`, or `armor_or_shield`. |
| `hp_per_level` | integer, optional | Hit points for every level of the class, once the feature is reached (Draconic Resilience: 1, so 3 at level 3). |
| `unarmored_ac` | ability, optional | Without armor, AC is 10 + Dexterity modifier + this ability's modifier (Unarmored Defense: `con` for the Barbarian, `wis` for the Monk; Draconic Resilience: `cha`). A Shield still adds, unless `unarmored_no_shield`. |
| `unarmored_no_shield` | boolean, optional, with `unarmored_ac` | A Shield stops it (the Monk's Unarmored Defense). |
| `text` | string | |

`raises`, `raise_by` and `raise_max` go together. The SRD's Primal Champion, for instance:

```json
{"kind":"class_feature","name":"Primal Champion","class":"Barbarian","level":20,"raises":["str","con"],"raise_by":4,"raise_max":25}
```

Character creation and levelling up apply them at the feature's level, and the sheet's score check allows the higher maximum. Creation and levelling up also add `hp_per_level`, and the sheet applies the speed, hit point and AC fields in its numbers. Without armor, the sheet takes the best AC the character has: each feature's `unarmored_ac`, Mage Armor, or 10 + Dex. For data without the field, it still knows the SRD's Unarmored Defense by class.

The same feature name can appear at several levels. A class's subclass feature ("Paladin Subclass" at level 3) is an ordinary `class_feature`.

### Limited uses

A `class_feature`, a `feat` or a `species_trait` with uses that run out and come back on a rest (Rage, Boon of Fate, Breath Weapon) says how many with exactly one of these:

| Field | Type | |
|---|---|---|
| `uses` | object | Uses by level: `{"1": 2, "3": 3}` is 2 from level 1 and 3 from level 3. The class's level for a class feature; the character's level for a feat or a species trait. |
| `uses_ability` | ability | As many as this ability's modifier, at least 1 (Bardic Inspiration: `cha`). |
| `uses_proficiency` | boolean | As many as the proficiency bonus. |
| `uses_per_level` | integer | So many for each level of the class (of the character, for a feat or species trait), 1–20 (Focus Points: 1; Lay on Hands' pool: 5). |

And with them:

| Field | Type | |
|---|---|---|
| `uses_reset` | required with uses | When they come back: `long` (a long rest), `short` (a short or long rest), or `short-one` (one on a short rest, all on a long rest). |
| `uses_short_from` | integer, optional | The class level from which they come back on a short rest too (Bardic Inspiration: 5, for Font of Inspiration). |
| `uses_name` | string, optional | What the uses are called, when it isn't the feature's name ("Focus Points" for Monk's Focus). |

When a feature appears at several levels (Action Surge at 2 and 17), give the uses on its first record, with every step. The sheet's Resources page reads them; for a feature or trait without them it falls back to its own SRD table. A species trait's uses go on a `species_trait` record (see [species](Data-format-species-and-backgrounds#species-species_variant-and-species_trait)).

```json
{"kind":"class_feature","name":"Rage","class":"Barbarian","level":1,"uses":{"1":2,"3":3,"6":4,"12":5,"17":6},"uses_reset":"short-one"}
```

[← The data format](Data-format)
