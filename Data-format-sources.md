# Data format: Sources

## `source`: required, once per file

Says where a file's records come from and under what terms. Tome shows `attribution` in the footer of every sheet that uses the data.

| Field | Type | |
|---|---|---|
| `title` | string | Shown as each entry's source when you read it, in the Rules data list and in the footer, e.g. "SRD 5.2.1". |
| `version` | string, optional | |
| `license` | string | E.g. "CC-BY-4.0", or "Homebrew, all rights reserved". |
| `attribution` | string, optional | The notice the license requires, verbatim. |
| `url` | string, optional | |

[← The data format](Data-format)
