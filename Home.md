# Terminal Text Format Wiki

## Overview
`terminal_text_format.py` is designed to format paragraph-style text, like outputs from language models (e.g., GPT). It's especially useful for cleaning and formatting text copied from fixed-width terminal windows. Note: This script works best with paragraph text and may have unintended effects on other text formats.

## Requirements
- Python 3

## How to Use
1. Run the script with `python3 terminal_text_format.py`.
2. Paste or type your paragraph text into the terminal.
3. Press Ctrl+C to finish the input.
4. The script will output the formatted text to `output.txt` in the current directory.

## Features & Limitations
- **Designed for Paragraph Text**: Ideal for text outputs from language models or similar sources. Not suitable for non-paragraph text like tables or code.
- **Regular Expressions Used**:
  - Replaces line breaks (`\\r\\n`) with a single space: `re.sub(r'[\\r\\n]', ' ', text)`
  - Converts every four spaces to two newlines (`\\n\\n`): `re.sub(r'    ', '\\n\\n', text)`
  - Note: These regex operations are tailored for paragraph text and may alter other text formats unexpectedly.