---
name: python-script-writer
description: >-
  Write, review, debug, or test a standalone, single-file Python 3 script.
  Use for independent .py command-line tools, one-off automation, file processing,
  API calls, and inline script dependencies (PEP 723). Prefer uv run when uv is
  available and use python3 otherwise. Skip Python projects, packages, notebooks,
  and modules that depend on application code.
license: GFDL-1.3-or-later
metadata:
  author: Jim@ChenJ.im
---

# Python Script Writer

Deliver one `.py` file that can run outside the repository. A helper stored in a larger repository qualifies if it works when copied out on its own. If it needs the application's imports or build system, use the project's conventions instead and stop applying this skill.

## Workflow

1. Identify how the caller launches the script, the target Python version, and the expected inputs and side effects. Check which tools the target environment provides.
2. For a review, read the script without changing or running it. Report each concrete failure with its location, triggering input, and suggested fix.
3. For a change, preserve the existing invocation, working directory, output format, and exit codes unless the request changes them. Keep existing attribution and follow applicable license conventions.
4. Choose the runner below, implement the change in the script, and verify it with disposable inputs. Give the user the exact command to run it.

## Choose the runner

Check for `uv` on the target's `PATH` (for example, `command -v uv` on POSIX). Choose the command **before** execution. Never use `uv run script.py || python3 script.py`. A failure can occur after the script has already modified files or sent a request.

| Environment | Command |
| --- | --- |
| `uv` available, script has inline metadata | `uv run script.py --help` |
| `uv` available, no inline metadata | `uv run --no-project script.py --help` |
| No `uv`, compatible Python 3 available | `python3 script.py --help` |

Replace `--help` with the script's actual arguments. If the target is unknown, give both launch options. If neither runner is available, report the missing prerequisite. Keep runner selection outside the Python code.

Prefer the standard library when it meets the requirements. A standard-library script needs no metadata unless it requires a specific Python version. For a version requirement alone, include `dependencies = []` in the metadata block. Without metadata, `--no-project` goes before the filename so uv skips any surrounding project.

### Third-party dependencies

Declare direct dependencies in a single PEP 723 comment block near the top of the file. Use distribution names, which can differ from import names. Set `requires-python` to the supported range for the target, syntax, and libraries. Keep the block accurate even when writing on a machine without uv.

For example, `latest.py` compares Python package versions. String comparison would rank `1.9` above `1.10`.

```python
# /// script
# requires-python = ">=3.10"
# dependencies = ["packaging>=23"]
# ///
"""Print the highest of the supplied Python package versions."""

import argparse

from packaging.version import Version


def main() -> int:
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("versions", nargs="+", type=Version)
    args = parser.parse_args()
    print(max(args.versions))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

With uv, run `uv run latest.py 1.9 1.10`. The result is `1.10`. uv reads the block and ignores surrounding project dependencies. It may download a compatible interpreter and packages. Check network restrictions before running it.

Edit the block directly or use `uv add --script latest.py 'packaging>=23'` to add the requirement to a script. Check any generated version constraints against the target. See [Running scripts | uv][uv-scripts] for the metadata syntax.

### Without uv

Plain Python treats the block as comments. Check `python3 --version` against `requires-python` and use a compatible interpreter. If the installed packages satisfy all declared version constraints, run `python3 latest.py 1.9 1.10` directly.

Otherwise, give setup commands for a dedicated virtual environment outside the deliverable. Match the inline requirements exactly. This POSIX example requires Python 3.10 or newer with `venv` and pip support. Some distributions package these separately.

```sh
python3 -m venv "$HOME/.venvs/latest"
"$HOME/.venvs/latest/bin/python" -m pip install 'packaging>=23'
"$HOME/.venvs/latest/bin/python" latest.py 1.9 1.10
```

Keep installation out of the script. Do not modify system Python or generate a `pyproject.toml`, requirements file, or lockfile for this task.

## Write the script

Keep argument parsing and side effects inside `main()`. Use `argparse` for CLI options and short functions for processing. Guard the entry point so importing the file does not execute the command. For direct execution on POSIX, `#!/usr/bin/env python3` uses the caller's Python environment and skips uv dependency resolution.

For example, `count_lines.py` counts lines in a UTF-8 file without loading the entire file into memory.

```python
#!/usr/bin/env python3
"""Count lines in a UTF-8 file."""

import argparse
import sys
from pathlib import Path


def main() -> int:
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("file", type=Path)
    args = parser.parse_args()
    try:
        with args.file.open(encoding="utf-8") as stream:
            count = sum(1 for _ in stream)
    except OSError as exc:
        print(f"{parser.prog}: {exc}", file=sys.stderr)
        return 1
    except UnicodeDecodeError:
        print(f"{parser.prog}: {args.file}: invalid UTF-8", file=sys.stderr)
        return 1
    print(count)
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

### Failure modes to check

- **Diagnostics:** Reserve stdout for results. Send actionable errors to stderr. For new CLIs use status `0` for success, `1` for operational failures, and `2` for argument errors. Catch expected exceptions close to the operation that can fail. Let unexpected bugs surface.
- **Paths:** Resolve user paths relative to the caller's working directory. Use `pathlib.Path` and context managers. Pass `--` before a positional filename starting with a dash.
- **Partial writes:** Validate inputs before destructive changes. For replacements, write a temporary file in the destination directory, close it, then call `os.replace` on success. Clean up on failure and preserve required permissions.
- **Subprocesses:** Pass an argument list to `subprocess.run` without a shell. Use `check=True` when any nonzero status indicates failure. Handle missing executables and set timeouts where a child can hang.
- **API calls:** Set timeouts, handle HTTP errors, and respect rate limits. Retry only operations safe to repeat. Read credentials from the environment and keep them out of diagnostics.

## Verify changes

1. Check syntax with the target interpreter. For example, use `uv run --no-project --python 3.10 python -m py_compile latest.py` to check the example's minimum version if available. This command does not read inline metadata. Without uv, run `python3 -m py_compile script.py` with the chosen Python or substitute the virtual environment's interpreter. Run `ruff check script.py` if Ruff is available.
2. Run the chosen command on a disposable copy outside the repository. Exercise a successful case and a relevant failure. Check stdout, stderr, exit status, and any file changes. For `count_lines.py`, try a path with spaces and a missing file. For `latest.py`, try an invalid version.
3. Run existing tests that cover the change. If additional tests are requested, prefer standard-library tools such as `unittest` and `tempfile`. Keep the delivered script independent of test infrastructure.
4. Report the checks run and anything left unverified. Do not execute untrusted scripts or test against production data or live credentials.

[uv-scripts]: https://docs.astral.sh/uv/guides/scripts/#declaring-script-dependencies
