# Regex Tester

A tiny single-file web tool to test regular expressions live in your browser. Type a pattern and some text — matches highlight instantly, with match positions and capture groups listed below.

No build step, no dependencies, no server: everything runs locally in the page, nothing is uploaded.

## Features

- Live highlighting of all matches as you type
- Flags `g i m s u` with checkboxes (or type them directly)
- Match details: index range, matched text, and capture groups (`$1`, `$2`, …)
- One-click presets: email, URL, date, US phone, hashtag, hex color, numbers, words
- Clear, human-readable error message for invalid patterns
- Copy the highlighted result to the clipboard

## Usage

Open `index.html` in any browser, or serve the folder with any static server:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

1. Enter a regular expression in the pattern box (without the surrounding `/ /`).
2. Pick flags — `g` (global) is on by default.
3. Paste or type your test string.
4. Matches are highlighted in yellow/blue and listed with their positions and groups.

## Example

Pattern: `\b[\w.+-]+@[\w-]+\.[\w.]+\b` with flag `g` finds every email address in the test text.

## License

MIT — do whatever you like with it.
