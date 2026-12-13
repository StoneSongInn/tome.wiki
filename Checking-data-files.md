# Data format: Checking data files

## Checking data files

`scripts/lint-data.js` runs the same checks as Tome on files you're editing, so a file it passes loads in Tome. It needs [Node.js](https://nodejs.org) 20 or later and nothing else. Give files that are used together at once, so names one file uses from another are found.

```sh
node scripts/lint-data.js rules/my-homebrew.jsonl tests/data/srd-5.2.1.jsonl
```

```text
my-homebrew.jsonl:4: unknown field lvl (did you mean "level"?)
my-homebrew.jsonl:9: item "Rope": category: "adventuring gear" is not one of … (did you mean "adventuring_gear"?)
2 problems. --fix fixes them all.
```

- **`--fix`:** fixes what it can be sure of and writes the file back. It fixes misspelled field names and kinds, values written differently from the format (`"Strength"` for `str`, `"1D6"` for `1d6`, `"10"` for `10`, `"yes"` for `true`, one name where a list is wanted), and tabs, Windows line breaks and invisible characters. It also lays each record out on one line, `kind` and `name` first, and converts format 1 files to format 2. It lists every change and every problem left to fix by hand. It doesn't change a line that isn't JSON or that gives a key twice.
- **`--check`:** fails if a file isn't laid out as `--fix` would write it.
- **`--to json` or `--to jsonl`:** writes a copy in the other kind of file beside the original. It never overwrites a file.
- **Exit status:** 0 when there are no problems, 1 when there are, 2 for a mistake in the command.

## In an editor

The [format's JSON Schema](https://github.com/StoneSongInn/tome/blob/main/docs/data-format.schema.json) (`docs/data-format.schema.json`) describes `.json` data files for editors: those that read schemas complete field names and underline mistakes as you type. In VS Code, add to your settings:

```json
"json.schemas": [{ "fileMatch": ["rules/*.json"], "url": "./docs/data-format.schema.json" }]
```

Write a `.json` file there, then convert it with `--to jsonl` if you want one.

## Format 1

Format 1 kept a class's table inside the class record, as lists of 20 levels, and a cantrip's damage as an object of levels. Tome still reads format 1 files and sheets, converting them as it loads. `node scripts/lint-data.js --fix FILE` rewrites a format 1 file in format 2.

[← The data format](Data-format)
