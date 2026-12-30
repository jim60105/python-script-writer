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
  author: Jim Chen <Jim@ChenJ.im>
---

# Python Script Writer

Deliver one `.py` file that can run outside the repository. A helper stored in a larger repository qualifies if it works when copied out on its own. If it needs the application's imports or build system, use the project's conventions instead and stop applying this skill.

## Workflow

1. Identify how the caller launches the script, the target platform and Python version, and the expected inputs and side effects. Inspect existing callers and tests. An explicit interpreter command overrides the shebang. Check compatibility with the oldest supported Python version.
2. For a review, read the script without changing or running it. Report each concrete failure with its location, triggering input, and suggested fix.
3. For a change, preserve the existing invocation, working directory, output format, and exit codes unless the request changes them.
4. Apply the [script header](#script-headers) when creating a script. Choose the runner, implement the change in the script, and verify it with disposable inputs. Give the user the exact command to run it.

## Script headers

Preserve existing copyright notices and license terms when editing a script. For a new script, follow the user's license choice and the target repository's header conventions. For a new personal standalone script with no overriding convention, use the GPL-3.0-or-later header below. Do not apply it to code under another license.

When a new header needs an author credit, resolve it when writing the file.

1. Use the name and email the user specifies. For missing fields, run `git config --get user.name` for `{AUTHOR_NAME}` and `git config --get user.email` for `{AUTHOR_EMAIL}` in the script's destination directory.
2. If Git is unavailable or a value is missing, blank, or ambiguous, ask the user for the unresolved fields. Never infer the author from the skill's metadata.
3. Replace `{YEAR}` with the current year. Write the resolved values directly into the header. Do not leave placeholders or run Git from the generated script.

Keep the shebang on line one when present. If the script needs an encoding declaration, keep it on the first line or immediately after the shebang. Place the copyright and license notice next, followed by the optional PEP 723 block and a module docstring describing the script and its usage. Keep the notice outside the `# /// script` block.

```text
# Copyright (C) {YEAR} {AUTHOR_NAME} <{AUTHOR_EMAIL}>, licensed under GPL-3.0-or-later
#
# This program is free software: you can redistribute it and/or modify
# it under the terms of the GNU General Public License as published by
# the Free Software Foundation, either version 3 of the License, or
# (at your option) any later version.
#
# This program is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
# GNU General Public License for more details.
#
# You should have received a copy of the GNU General Public License
# along with this program. If not, see <https://www.gnu.org/licenses/>.
```

The examples below omit the notice for brevity.

### Share the module docstring with `--help`

Make the module docstring the first Python statement, before imports. Start with a one-line summary. Include a `Usage:` section with the script's filename and arguments, followed by `Examples:` with copyable commands. Show both the preferred `uv run` invocation and the `python3` fallback when supported. Mention any prerequisites for the fallback.

For new CLIs, pass `description=__doc__` and `formatter_class=argparse.RawDescriptionHelpFormatter` to `argparse.ArgumentParser`. This keeps the same text and line breaks in the source and `--help`. Let `argparse` generate the option list from the argument definitions.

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
"""Print the highest of the supplied Python package versions.

Usage:
    uv run latest.py VERSION [VERSION ...]
    python3 latest.py VERSION [VERSION ...]

Plain Python requires Python 3.10 or newer with packaging>=23 installed.

Examples:
    uv run latest.py 1.9 1.10
    python3 latest.py 2.0rc1 2.0
"""

import argparse

from packaging.version import Version


def main() -> int:
    parser = argparse.ArgumentParser(
        description=__doc__,
        formatter_class=argparse.RawDescriptionHelpFormatter,
    )
    parser.add_argument("versions", metavar="VERSION", nargs="+", type=Version)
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

Keep argument parsing and side effects inside `main()`. Use `argparse` for CLI options and short functions for processing. Guard the entry point so importing the file does not execute the command.

For direct execution on POSIX, add a shebang and set the executable bit with `chmod +x script.py`. The `#!/usr/bin/env python3` shebang uses the caller's Python environment and skips uv dependency resolution. Omit the shebang for a new file intended only for invocation through an interpreter.

For example, `count_lines.py` counts lines in a UTF-8 file without loading the entire file into memory.

```python
#!/usr/bin/env python3
"""Count lines in a UTF-8 file.

Usage:
    uv run --no-project count_lines.py FILE
    python3 count_lines.py FILE

Examples:
    uv run --no-project count_lines.py input.txt
    python3 count_lines.py "two words.txt"
"""

import argparse
import sys
from pathlib import Path


def main() -> int:
    parser = argparse.ArgumentParser(
        description=__doc__,
        formatter_class=argparse.RawDescriptionHelpFormatter,
    )
    parser.add_argument("file", metavar="FILE", type=Path)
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

- **Diagnostics:** Reserve stdout for results. Send actionable errors to stderr. For terminal diagnostics, use red for errors, yellow for warnings, and gray for information. Reset the color after each message. Omit color when `sys.stderr.isatty()` is false or `NO_COLOR` is nonempty.
- **Exit status:** For new CLIs use `0` for success, `1` for operational failures, and `2` for argument errors. Catch expected exceptions close to the operation that can fail. Let unexpected bugs surface.
- **Paths:** Resolve user paths relative to the caller's working directory. Use `pathlib.Path` and context managers. Pass `--` before a positional filename starting with a dash. When accepting patterns, specify whether the shell or the script expands them, and define the result when nothing matches.
- **Partial writes:** Validate inputs before destructive changes. For replacements, write a temporary file in the destination directory, close it, then call `os.replace` on success. Preserve required permissions. Remove failed staging files in `finally` without masking the original error. Use `tempfile.TemporaryDirectory` for scratch data.
- **Subprocesses:** After parsing arguments, check required commands for the selected operation with `shutil.which` before changing files. Pass an argument list to `subprocess.run` without a shell. Use `check=True` when any nonzero status indicates failure. Handle launch failures and set timeouts where a child can hang.
- **API calls:** Default to GET unless the request specifies another method. Set timeouts, handle HTTP errors, and respect rate limits. Retry only operations safe to repeat. Read credentials from the environment and keep them out of diagnostics and traces.

## Choose tests and verify changes

Use lightweight checks for a standalone helper. Run existing tests that cover the change. When the user asks for tests or the script already has a test suite, read [Testing a standalone script](references/testing.md). Reuse existing test conventions, otherwise prefer `unittest`. Target at least 85% statement coverage of the script for formal tests. Keep test tooling out of the delivered `.py` file.

1. Check syntax on a disposable copy with the target interpreter. For example, use `uv run --no-project --python 3.10 python -m py_compile latest.py` to check the example's minimum version if available. This command does not read inline metadata. Without uv, run `python3 -m py_compile script.py` with the chosen Python or substitute the virtual environment's interpreter.
2. Run `ruff check script.py` if Ruff is available. Resolve findings. Suppress only a specific false positive with a reason next to the directive.
3. Inspect the code before execution. If `--help` exits before side effects, run it and check that the docstring's usage and examples retain their line breaks and indentation. Never run untrusted code or test with production data or live credentials. If no safe runtime check exists, report that limit.
4. Run the chosen command outside the repository on disposable inputs. Exercise a successful case and a relevant failure. Check stdout, stderr, exit status, and any file changes. For `count_lines.py`, try a path with spaces and a missing file. For `latest.py`, try an invalid version.
5. Fix failures caused by the change and rerun affected checks. Report the commands run, results, and anything left unverified.

[uv-scripts]: https://docs.astral.sh/uv/guides/scripts/#declaring-script-dependencies
