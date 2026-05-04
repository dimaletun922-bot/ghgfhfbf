\# Random Password Generator



\## Author

*Dmitrii Letun*



\## Description

A Python GUI application (using `tkinter`) for generating secure random passwords with customizable parameters. The app saves generation history to a JSON file, validates user input, and automatically copies the generated password to the system clipboard.



\## Features

\- Adjustable password length via slider (4 to 64 characters)

\- Character set selection: Letters, Digits, Special Characters

\- Instant generation with automatic clipboard copying

\- History table with timestamps

\- Persistent history saving/loading in `password\\\_history.json`

\- Input validation for length and character sets



\## Requirements

\- Python 3.8+

\- Standard libraries: `tkinter`, `random`, `json`, `string`, `datetime`, `os` (pre-installed with Python)



\## Installation \& Usage

1\. Ensure Python 3 is installed on your system.

2\. Download or clone the `main.py` file.

3\. Run the application via terminal:

&#x20;  ```bash

&#x20;  python main.py

