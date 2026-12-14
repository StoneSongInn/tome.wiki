# Rules data format (version 2)

Tome loads rules from data files in the format below: spells, classes, items and the rest of what the sheet looks up. Where those files come from is up to whoever makes them. The SRD 5.2.1's are in [srd-data](https://github.com/StoneSongInn/srd-data). `examples/homebrew.jsonl` is a small invented example of every kind of record.

Every record is flat: keys with plain values (text, numbers, true or false, or a list of names). Nothing is nested.

```json
{"kind": "spell", "name": "Ember Mote", "level": 0, "classes": ["Lampwarden"], "cantrip_damage": "1d6", "text": "A spark leaps from your hand."}
```

**Checking and fixing files:** `node scripts/lint-data.js FILE...` lists every problem with its line and a likely fix, and `--fix` fixes what it safely can and lays the file out. See [Checking data files](Checking-data-files#checking-data-files).

`web/static/rules.js` implements this document: if they disagree, it's a bug in one of them.

A sheet uses the files chosen on Tome's start screen, or with **Rules data** in the top bar (under **⋯** on a phone), and keeps a copy of them in its file. Choosing files replaces the rules data a sheet has, except the sources ticked to keep. A copy of Tome can also be built with files in it (`node scripts/build.js --rules FILE`), which its start screen then offers. Every file is checked first, and if any check fails, nothing changes. A sheet's copy is checked again each time the sheet opens, since a sheet file can come from anyone.

## Files

- **`.jsonl`:** one record per line, each a JSON object. Blank lines are ignored.
- **`.json`:** one JSON array of records.
- **Encoding:** UTF-8, with no byte-order mark.
- **Several files:** they combine into one reference, for example a rules file plus a homebrew file. A name used twice for the same kind is an error, and the error names both files.

## Records

Every record has a `kind` and, except `source` and `class_level`, a `name`. Fields not listed for a kind are an error, so typos are caught rather than ignored.

**Required fields** are only these: `title` and `license` for `source`; `hit_die` for `class`; `class` and `level` for `class_level`; `class` for `subclass`; `class` and `level` for `class_feature`; `species` for `species_variant` and `species_trait`; `feature_type` for `optional_feature`; `level` for `spell`; `category` for `item`; `ability` for `skill`. Every other field, `text` included, can be left out or set to `null`.

Names are written as they should be displayed ("Fire Bolt"). Tome matches them ignoring case, spacing and punctuation, so a character's "fire bolt" finds "Fire Bolt".

Values used throughout:

- **Ability:** `str`, `dex`, `con`, `int`, `wis` or `cha`.
- **Lists:** a JSON list of names, such as `["str", "con"]`.
- **Dice:** `NdM`, as in `1d10`: N from 1 to 99, M one of 4, 6, 8, 10, 12, 20 or 100. Weapon damage can also be a flat number from 0 to 999, as in `"1"`.
- **Numbers:** whole numbers are 0 or more (up to 1,000,000,000) unless a range is given; `weight` is any number, 0 or more.
- **Empty text:** a string that is empty or only spaces counts as left out, so a required field can't be `""`.

## Topics

- [Rules text](Data-format-rules-text)
- [Sources](Data-format-sources)
- [Classes](Data-format-classes)
- [Species and backgrounds](Data-format-species-and-backgrounds)
- [Feats and optional features](Data-format-feats)
- [Spells](Data-format-spells)
- [Items, equipment and short kinds](Data-format-items)
- [Checks](Data-format-checks)
- [Checking data files](Checking-data-files)
