# Field Picker

A single-page tool for pulling chosen fields out of delimited text (colon-separated by default) and saving the result as a `.txt` file. No install, no server — all processing happens in your browser.

**Live:** https://0xrumin.github.io/field-picker/

## What it does

- **Load data** by dropping a `.txt` file onto the box, choosing a file, or pasting/typing lines (it auto-loads as you type).
- **See every field position** with a sample value taken from the first record.
- **Pick fields in any order** — tap the field tiles, or type positions (1-based), e.g. `1:2:4:6:8` (ranges like `1-3` work too). Tap a selected field again to remove it.
- **Reorder the selected fields** by dragging the chips or using the ‹ › arrows — the output column order follows.
- **Choose separators** — input and output both default to `:`; use `\t` for Tab or `\n` for newline (one field per line).
- **Options:** trim spaces around each field, skip lines missing a picked field, and remove duplicate output lines.
- **Preview** the result, then **Download .txt** or **Copy**.

Built to handle **100k+ lines** — the live preview is computed cheaply and the full file is only assembled when you download.

## Example

Input line (10 colon-separated fields):

```
alice:pw_a1b2:SECRET3:alice@mail.com:emailpw5:tag6:token7:ct0_8:hash9:longhex10
```

Picking `1:2:4:6:8` gives:

```
alice:pw_a1b2:alice@mail.com:tag6:ct0_8
```

## Privacy

Everything runs client-side. Your data is never uploaded — the file you save is generated locally in the browser.

## Use it offline

Open the [live page](https://0xrumin.github.io/field-picker/), or download `index.html` from this repo and open it in any browser. It works fully offline.
