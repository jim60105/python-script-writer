# Testing a standalone script

Use this guide when the user asks for tests or the script has an existing suite. Keep the script runnable on its own. Unless the user wants persistent tests, put the test harness and a copy of the script in a fresh temporary directory. Run the commands below there.

## Exercise the CLI

Save the standard-library example from [Python Script Writer](../SKILL.md#write-the-script) as `count_lines.py`. On POSIX, run `chmod +x count_lines.py` for the example's shebang. Save this test beside it as `test_count_lines.py`. Each case runs the script from a different working directory so resolving user paths relative to the script would fail.

```python
import os
import subprocess
import sys
import tempfile
import unittest
from pathlib import Path

SCRIPT = Path(__file__).resolve().with_name("count_lines.py")


class CountLinesTest(unittest.TestCase):
    def setUp(self):
        work = tempfile.TemporaryDirectory()
        self.addCleanup(work.cleanup)
        self.cwd = Path(work.name)

    def invoke(self, *args):
        command = [sys.executable]
        if os.environ.get("MEASURE_COVERAGE") == "1":
            command.extend(["-m", "coverage", "run", "--append",
                            "--data-file", str(SCRIPT.with_name(".coverage"))])
        return subprocess.run(
            [*command, SCRIPT, *args], cwd=self.cwd, capture_output=True,
            text=True, timeout=10, check=False,
        )

    def test_unterminated_last_line(self):
        name = "-two words.txt"
        (self.cwd / name).write_bytes(b"first\nsecond")
        result = self.invoke("--", name)
        self.assertEqual((result.returncode, result.stdout, result.stderr), (0, "2\n", ""))

    def test_missing_argument(self):
        result = self.invoke()
        self.assertEqual((result.returncode, result.stdout), (2, ""))
        self.assertIn(SCRIPT.name, result.stderr)

    def test_missing_file(self):
        result = self.invoke("missing.txt")
        self.assertEqual((result.returncode, result.stdout), (1, ""))
        self.assertIn("missing.txt", result.stderr)

    def test_bad_encoding(self):
        (self.cwd / "bad.txt").write_bytes(b"\xff")
        result = self.invoke("bad.txt")
        self.assertEqual((result.returncode, result.stdout), (1, ""))
        self.assertIn("invalid UTF-8", result.stderr)
```

Run `uv run --no-project python -m unittest -v test_count_lines.py` or, without uv, `python3 -m unittest -v test_count_lines.py`. The tests launch the same interpreter as the test runner. For scripts with inline dependencies, supply the declared packages to that interpreter separately. Test the actual `uv run` command or executable shebang independently when callers rely on it.

## Adapt the cases

- Cover boundaries that change the result, such as empty input, an unmatched pattern, or a final line without a newline. Pass stdin with `subprocess.run(input=...)` for filter scripts.
- For file writers, check the resulting contents. Force a failure after staging begins and verify the original survives and temporary files are removed.
- For imported functions, use `unittest.mock.patch` where the function looks up a dependency. A patch in the parent process does not reach a CLI subprocess. For CLI tests, use a local HTTP fixture or prepend a temporary directory of controlled executables to the child's `PATH`. Keep the original search path after it.

## Measure coverage

Measuring only the `unittest` parent misses the child script. The example runs each child under coverage.py when `MEASURE_COVERAGE=1`. It appends results sequentially to a shared data file in the disposable directory. Start each measurement in a fresh directory to avoid counting old runs.

```sh
MEASURE_COVERAGE=1 uv run --no-project --with coverage python -m unittest -v test_count_lines.py
uv run --no-project --with coverage python -m coverage report -m --fail-under=85 count_lines.py
```

Without uv, use a Python environment with coverage.py installed and replace `uv run --no-project --with coverage python` with that environment's Python executable in both commands. Keep coverage.py out of the script's runtime dependencies.

Check the target script's row in the report. If coverage.py is unavailable or the script is absent from the report, state that coverage was not measured. Passing tests alone do not establish coverage.
