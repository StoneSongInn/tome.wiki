# Data format: Items, equipment and short kinds

## `item`

| Field | Type | |
|---|---|---|
| `category` | string | `melee_weapon`, `ranged_weapon`, `ammunition`, `light_armor`, `medium_armor`, `heavy_armor`, `shield`, `adventuring_gear`, `tools`, `artisans_tools`, `gaming_set`, `instrument`, `spellcasting_focus`, `food_and_drink`, `mount`, `tack_and_harness` or `vehicle`. |
| `weight` | number, optional | Pounds. |
| `cost_cp` | integer, optional | In copper pieces: 1 gp is 100. |
| `weapon_category` | optional | `simple` or `martial`. |
| `damage`, `versatile_damage` | dice, optional | |
| `damage_type` | string, optional | |
| `properties` | string[], optional | `ammunition`, `finesse`, `heavy`, `light`, `loading`, `reach`, `thrown`, `two_handed`, `versatile`. |
| `mastery` | string, optional | A `weapon_mastery` name. |
| `range` | string, optional | Normal/long in feet: "80/320". |
| `ac` | integer, optional | Base AC for armor, or the bonus for a shield. |
| `stealth_disadvantage` | boolean, optional | |
| `strength_requirement` | integer, optional | |
| `text` | string, optional | |

## `starting_equipment`

One thing in one of the starting equipment options of a class or background: "Choose A or B: (A) Greataxe, 4 Handaxes, Explorer's Pack, and 15 GP; or (B) 75 GP" is six records. It has no `name`.

| Field | Type | |
|---|---|---|
| `class` or `background` | string | Whose option it is: give one. |
| `option` | string | `A` to `H`. |
| `item` | string | An item. |
| `choose` | string[] | Or a choice of two or more items, such as the forms of a Holy Symbol. |
| `choose_category` | string[] | Or a choice of any item of these categories (as `item`'s `category`), such as a Musical Instrument. |
| `other` | string | Or something that isn't an item in the data, such as a Spellbook. |
| `gp` | integer | Or gold pieces. |
| `quantity` | integer, optional | How many of an `item` or `other`, 1 to 999; 1 if left out. |
| `note` | string, optional | Shown beside it, such as "Arcane Focus" or "prayers". |

Each record gives exactly one of `item`, `choose`, `choose_category`, `other` or `gp`.

```json
{"kind": "starting_equipment", "class": "Barbarian", "option": "A", "item": "Handaxe", "quantity": 4}
{"kind": "starting_equipment", "class": "Cleric", "option": "A", "choose": ["Amulet", "Emblem", "Reliquary"], "note": "Holy Symbol"}
{"kind": "starting_equipment", "class": "Barbarian", "option": "B", "gp": 75}
```

## Short kinds

`skill`: `ability` and `text`. `condition`: `text`. `weapon_mastery`: `text`. `language`: `type` (`standard` or `rare`), optional `typical_speakers` and `script`.

[← The data format](Data-format)
