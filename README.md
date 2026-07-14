# Python Log Analyzer

Simple Python tool to analyze log files, filter lines by a keyword (e.g. `ERROR`), and generate a summary report.

## Features

- Reads a log file (default: `app.log`)
- Prompts for a keyword to search (e.g. `ERROR`, `INFO`, `WARNING`)
- Counts:
  - Total number of lines
  - Number of lines that contain the keyword
- Writes results to `summary.txt`
- Prints matching lines in the report

## Requirements

- Python 3.x

## How to Run

1. Place your log file in the same folder and name it `app.log` (or enter another file name when prompted).
2. Run:

```bash
python log_analyzer.py
er-py
