# Running tests locally

Use a fresh Git checkout of the revision under review. Run commands from
the directory containing `tests/`. A Git checkout preserves executable
bits and provides the history needed by Git-based checks.

## Prepare the environment

Follow the [setup instructions](../social/how_to_contribute.md) for your
platform. On Debian or Ubuntu, use the listed APT packages. In Termux,
use the listed `pkg` packages and clone into the app’s home directory so
that scripts can run with their checked-in permissions. For JavaScript
syntax and interaction tests, also install Node.js (`nodejs`).

```bash
git rev-parse --show-toplevel
python3 --version
command -v bash jq git node
```

## Full suite

Review the checkout first. Some tests run shell entry points and can
trigger dependency setup. Use an isolated test environment without
personal credentials or production data. You can start discovery
directly without opening the interactive menu.

```bash
python3 -m unittest discover -s tests -v
```

Check the final exit status and summary. Look for the first traceback
under `FAIL` or `ERROR`. A skip means a check did not run. For instance,
if Node.js is unavailable, install it and repeat the website checks.

## Narrow down a failure

```bash
python3 -m unittest discover -s tests -p test_website.py -v
python3 -m unittest discover -s tests -p test_website.py -k javascript -v
git diff --check
```

After a fix, rerun the failing test and then the full suite. Report the
platform, Python version, commands, counts, skips and any untested
platforms in the [pull request](../.github/PULL_REQUEST_TEMPLATE.md).
If a failure looks unrelated, compare the same command on the base commit
in a separate checkout. Redact private paths and data from logs.
