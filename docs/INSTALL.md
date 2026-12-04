# Set Up and Run LogLens

LogLens is a local Python command-line tool that counts records in CSV log files. These instructions are for computing students and new technical interns who know the basics of CSV files and terminal commands but have not used LogLens before.

LogLens reads the input file on your computer. It does not modify the file or upload its contents. It counts log records; it does not diagnose system problems.

## Before you start

You need:

- **Python 3.10 or newer.** You can use `python`, `python3`, or `py` as your Python launcher, depending on your computer.
- A terminal or command prompt.
- A CSV log file that includes the headers `timestamp`, `level`, and `message`.

LogLens uses the Python standard library. **You do not need to install a package or run `pip install`.**

## Get the project files

1. On the LogLens GitHub repository page, select **Code > Download ZIP**.
2. Extract the ZIP file.
3. Open a terminal and go to the extracted project folder that contains `loglens.py`. This is the **repository root**. The sample file is at `data/sample_logs.csv` inside this folder.
4. From the repository root, run:

   ```bash
   python loglens.py --help
   ```

   The command displays the available options. If `python` is not your Python launcher, use `python3` or `py` instead.

## Run LogLens

Run these commands **from the repository root**.

### Count ERROR records in the sample file

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:

```text
Records matching ERROR: 2
```

### Count all records in the sample file

Leave out `--level` to count every record:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

### Use your own CSV file

Replace `data/sample_logs.csv` after `--file` with the path to your CSV file. The file must include the column headers `timestamp`, `level`, and `message`. If you use `--level`, the value must be `INFO`, `WARN`, or `ERROR` in uppercase. The `--file` option is required; `--level` is optional.

For a summary of features and options, see the [LogLens README](../README.md).

## Troubleshooting

| Problem | What to check |
| --- | --- |
| The Python command does not work | Confirm you have Python 3.10 or newer. Try `python3` or `py` instead of `python`. |
| The CSV file cannot be found | Run the command from the repository root, and check the path after `--file`. |
| The CSV format is rejected | Make sure the headers include `timestamp`, `level`, and `message`, spelled exactly as shown. |
| A log level is rejected | Use `INFO`, `WARN`, or `ERROR` in uppercase after `--level`. |
| The command is missing a required argument | Make sure the command includes `--file` followed by a CSV path. |

If you still need help, report the issue through GitHub Issues with the command you used and a description of the error. **Do not post private or sensitive log data publicly.** If an example is needed, use a small, sanitized sample rather than the original log file.
