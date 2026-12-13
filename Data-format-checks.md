# Data format: Checks

## Checks when files are chosen

- **Structure:** every record has a known `kind`, the fields listed for it, and the right types and values.
- **References:** every name a record refers to exists: a subclass's class; a class feature's class and subclass; a species variant's species; a spell's classes; a weapon's mastery; a background's feat; a class's skill options; a class level's class; a species' or background's languages; a starting equipment's class or background and items.
- **JSON:** no key appears twice in one object, and nothing is nested more than 8 levels deep.
- **Limits:** files up to 50 MiB, strings up to 50,000 bytes (UTF-8), and no control or invisible characters except the line break `\n` (tabs and carriage returns are rejected too).
- **Where:** each problem names the file and the line (`.jsonl`) or record number (`.json`).
- **Characters:** before new files replace a sheet's rules data, Tome lists the character's class, species, lineage, background, spells and items that the new data doesn't have. Those entries stay on the sheet as the player's own, keeping their notes, without rules text.

[← The data format](Data-format)
