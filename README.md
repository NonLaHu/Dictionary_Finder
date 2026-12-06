# Dictionary_Finder

[![Python 3](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white&style=flat-square)](https://www.python.org/)
[![PySide6](https://img.shields.io/badge/GUI-PySide6-41CD52?style=flat-square)](https://doc.qt.io/qtforpython-6/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

An offline English dictionary search, letter-statistics analysis, and automation toolkit featuring both a **PySide6** desktop GUI and a zero-dependency **HTML/JS** browser search interface backed by local JSON dictionary data (`merged.json`).

---

## Features

- **Desktop Dictionary App (`powerful.py` and variants):** Fast local word search over `merged.json` with PySide6 UI, starting/ending letter statistics, keyboard shortcuts, and optional Windows input/OSK automation helpers (`powerful_click.py`, `powerful_target.py`, `powerful_virtual.py`).
- **Browser Dictionary Search (`html.html`):** Standalone dark-mode HTML interface that loads local JSON dictionary and statistics files directly in the browser.
- **Letter Frequency & Meaning Analysis (`average.py`):** Computes per-letter word counts, meaning counts, synonyms, and antonyms from `merged.json` into `letter_analysis.json`.
- **Windows OSK Calibration (`coordinate.py`):** Records Windows On-Screen Keyboard row endpoint clicks (`Q`, `P`, `A`, `L`, `Z`, `M`) via `pynput` and interpolates key coordinates into `key.json`.

---

## Prerequisites

```bash
pip install PySide6 pynput
```

*(Note: `html.html` and `average.py` require no third-party packages beyond a modern browser / Python standard library.)*

---

## Usage

### Launch Desktop UI
```bash
python3 powerful.py
```

### Run Browser Search UI
Open `html.html` in any browser and load `merged.json`, `starting_stats.json`, and `letter_analysis.json`.

### Regenerate Letter Statistics
```bash
python3 average.py
```

### Calibrate Windows On-Screen Keyboard Coordinates
```bash
python3 coordinate.py
```

---

## Project Structure

```text
Dictionary_Finder/
├── powerful.py            # Main PySide6 dictionary desktop application
├── powerful_click.py      # Click-based automation variant
├── powerful_target.py     # Target-window automation variant
├── powerful_virtual.py    # Virtual input automation variant
├── html.html              # Standalone browser dictionary search UI
├── average.py             # Generates letter_analysis.json from merged.json
├── coordinate.py          # Windows OSK key coordinate calibrator -> key.json
├── listerner.py           # Keyboard press/release debug listener (pynput)
├── merged.json            # Offline dictionary dataset
├── letter_analysis.json   # Per-letter dictionary statistics
├── starting_stats.json    # Starting-letter frequency data
├── ending_stats.json      # Ending-letter frequency data
└── key.json               # Calibrated OSK key coordinates
```

---

## License

This project is licensed under the [MIT License](LICENSE).
