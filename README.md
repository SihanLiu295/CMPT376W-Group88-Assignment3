# LogLens - v1.0

## Overview

LogLens is a local Python command-line tool for counting records in CSV log files.It allows users to count all records or filter records by log level. This guide is intended for undergraduates computing students and new technical interns who are familiar with basic CSV files and terminal operations but are new to LogLens.LogLens reports record counts.It does not repair log files or diagnose system failures.

## Requirements

Before using LogLens,make sure you have:
- Python 3.10 or newer
- Access to a terminal or command prompt.
- A CSV file that meets the input requirements described below.

LogLens uses only the Python standard library. No `pip install` commands or third-party dependencies are required.

## Get started

1. Download the project files from Github by selecting **Code > Download ZIP**.
2. Extract the downloaded ZIP file.
3. Open a terminal and navigate to the repository root, where `log lens.py` is located.
4. Running
   ```bash
   python loglens.py --help
   ```
   to verify that LogLens is ready to use.
If your Python launcher is `python 3` or `py` ,replace `python` with the appropriate command.

For additional setup guidance , see the [LogLens Installation Guide](docs/INSTALL.md).


## Input format

Loglens accepts log data in CSV file with the following column headers:
| Column | Description |
| --- | --- |
| `timestamp` | The time of the log event. |
| `level` | The log level of the record. |
| `message` | The message associated with the event. |

It expects CSV column headers named exactly `timestamp` , `level` and `message`

Accepted log levels are :
- `INFO`
- `WARN`
- `ERROR`
Log levels must be written in uppercase.

## Usage and Examples

Run the following commands from the repository root, where `loglens.py` is located.

### Command-line arguments

| Argument | Required | Description |
| --- | --- | --- |
| `--file` | Yes | Specifies the input CSV file. |
| `--level` | No | Filters records by `INFO`, `WARN`, or `ERROR`. |

If `--level` is omitted, LogLens counts all records.

### Example 1: Count ERROR records

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:

```text
Records matching ERROR: 2
```
This result indicates that the sample file contains two records with the `Error` log level.
### Example 2: Count all records

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

This result indicates that the sample file contains six log records in total

### View available options

To display the available command-line options, run:

```bash
python loglens.py --help
```

Depending on your system, you may need to use `python3` or `py` instead of `python`.



## Support and Issue Reporting

If you encounter an issue, first check the following:
| Problem | Suggested action |
| --- | --- |
| Python is unavailable or outdated | Verify that Python 3.10 or newer is available. Try `python3` or `py` if necessary. |
| File not found | Check the working directory and the path provided with ` --file ` .|
| Invalid CSV format | Verify that the required column headers are present. |
| Invalid log level | Use `INFO`,`WARN`,or `ERROR` in uppercase.|

If the problem still exist ,Report it through Github Issues.

When reporting an issue, include a clear description of the problem, the command used, and any relevant
error messages.

**Privacy reminder:** Do not share private or sensitive log data publicly.Provide a minimal, sanitized example instead.
