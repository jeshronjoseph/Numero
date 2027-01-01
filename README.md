<p align="center">
  <img src="icons/icon128.png" alt="Numero icon" width="96">
</p>

<h1 align="center">Numero</h1>

Chrome extension that spells out Google calculator results in words. Toggle between International (Million/Billion) and Indian (Lakh/Crore) formats.

| Without Numero | With Numero |
|---|---|
| <img src="screenshots/before.png" alt="Google calculator result without Numero" width="400"> | <img src="screenshots/after.png" alt="The same result spelled out by Numero" width="400"> |

## Installation

### 1. Download

1. On this GitHub page, click the green **Code** button.
2. Click **Download ZIP**.
3. Right-click the downloaded file, choose **Extract All**, then **Extract**.

### 2. Load the extension

1. Open `chrome://extensions`.
2. Turn on **Developer mode**.
3. Click **Load unpacked**.
4. Select the extracted folder that directly contains `manifest.json`.

### 3. Try it

Search a calculation on Google, such as `62^6`. Refresh any Google results tab that was already open.

## Features

- Full words for the result (e.g. "Fifty-Six Billion Eight Hundred Million...")
- Short form always shown too (e.g. "56.80 Billion")
- Toggle between **International** and **Indian** numbering, saved across sessions
- Decimals and negative numbers
- One-click copy of the full words text
- Long results collapse to one line with a click-to-expand arrow

### Indian format

<img src="screenshots/indian.png" alt="Numero showing the Indian numbering format" width="400">

## Notes

- Detection scans for the largest-font numeric text on the page, since Google's class names change often
- Results shown in scientific notation lose precision beyond the displayed digits. These are marked "(approx)"

## Files

- `manifest.json`: extension config (Manifest V3)
- `content.js`: detection, number-to-words conversion, UI
- `icons/`: icon at 16/32/48/128 px, plus SVG source

## License

Released under the [MIT License](LICENSE).
