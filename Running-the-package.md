To run the package, run the following in your terminal/CMD application:
```
ypkgupgr
```
Make sure the Python script location is in PATH! Otherwise, run:
```
python -m ypkgupgr
```
on Windows or
```
python3 -m ypkgupgr
```
on MacOS/Linux/Unix.

***

On Windows, if you want the package to update itself, you need to run the module:
```
python -m ypkgupgr
```
This does not apply to MacOS/Linux/Unix.

## Options
- `-?` or `--help`
  - Shows a list of all possible options. Overrides all other options except `--clear-log` and `--log-debug` and does not clear packages.
- `--clear-log`
  - Clears the log file before updating packages.
- `--log-debug`
  - Logs debug information.
- `--ignore`
  - Adds all following parameters to the ignore list. Does not update packages.
- `--unignore`
  - Removes all following parameters to the ignore list, if they are in there. Does not update packages.`
- `--unignore-all`
  - Clears the ignore list. Does not update packages.

Note: `--ignore` and `--unignore` will add/remove all options into/from the ignored file, but adding a valid option will still call it.