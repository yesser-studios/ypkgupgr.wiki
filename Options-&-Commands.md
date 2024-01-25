## Options:

- `-?` or `--help`
  - Shows a list of all possible options and exit. Does not log.
- `--clear-log`
  - Clear the log file before writing to it.
- `--log-debug`
  - Log debug information.
- `--ignore`
  - Add the package to the ignored file and exit. Using `ypkgupgr ignore [ARGS]` is preferred.
- `--unignore`
  - Remove the package from the ignored file (if present) and exit. Using `ypkgupgr unignore [ARGS]` is preferred.
- `--unignore-all`
  - Clear the ignored file and exit. Using `ypkgupgr unignore-all` is preferred.

--ignore and --unignore take an option, and can be used multiple times in one command.

## Commands:

- `ypkgupgr ignore [ARGS]`
  - Add all packages in the given arguments to the ignored file and exit.
- `ypkgupgr unignore [ARGS]`
  - Remove all packages in the given arguments from the ignored file and exit.
- `ypkgupgr unignore-all`
  - Clear the ignored file and exit.
- `ypkgupgr open-logs`
  - Open the logs directory with your default file explorer and exit.