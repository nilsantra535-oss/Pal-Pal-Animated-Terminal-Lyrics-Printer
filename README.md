# Pal Pal — Animated Terminal Lyrics Printer

A lightweight Python script that prints song lyrics character-by-character in the terminal with timed pauses between lines using `time` and `sys`.

## Features

- Typewriter-style character output (`sys.stdout.write` + `sys.stdout.flush`)
- Custom per-line delay timing with a fallback pause for trailing lines
- Zero external dependencies (uses only Python standard library modules)

## Requirements

- **Python 3.x**

## How to Run

1. Clone the repository:
   

2. Run the script:
   ```bash
   python main.py
   ```
   *(Replace `main.py` with your actual script filename if different.)*

## Customization

- **Lyrics:** Edit the `lyrics` list inside `print_lyrics()`.
- **Line delays:** Adjust values in `delays` to change pauses after each line.
- **Typing speed:** Modify `time.sleep(0.06)` inside the character loop to type faster or slower.