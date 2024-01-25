Here's a list of all options:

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