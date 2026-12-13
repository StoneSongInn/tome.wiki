# Data format: Rules text

## Rules text

`text` is plain text. The sheet always shows it escaped, so HTML or Markdown appears literally. Formatting:

- **Paragraphs:** separated by a blank line.
- **Lists:** lines starting with `• ` (a bullet and a space) form a list.
- **Tables:** consecutive lines that contain ` | ` form a table, and the first of them is the header row. A line just before them, without ` | `, is the caption.
- **Run-in headings:** "Name. Text…" on one line, as the rules books do. These are kept as written.

Example: `"Choose one:\n\n• Option one.\n• Option two.\n\nd4 | Effect\n1 | Nothing happens.\n2–4 | Something does."`

[← The data format](Data-format)
