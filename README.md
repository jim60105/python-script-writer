# Python Script Writer

Python Script Writer is an Agent Skill for standalone Python 3 scripts. The deliverable is a single `.py` file that can run outside its original repository. Python projects and application modules are out of scope.

## Installation

With Node.js and npm installed, run this command and select an assistant that supports Agent Skills:

```sh
npx skills add jim60105/python-script-writer
```

Add `-g` to install the skill across projects for the current account.

## Example requests

- “Write a standalone Python script that reads a CSV file and reports duplicate IDs. It needs to work on a machine with only Python 3.”
- “Make this script runnable with `uv run` after I copy it to another directory. Keep its existing command-line arguments.”
- “Review this batch rename script for cases where a failed operation could overwrite a file.”

## Running the generated script

The assistant prefers `uv run` when uv is available. It declares third-party packages inside the script using PEP 723 so uv can prepare the environment. Scripts that use only the standard library can run without installing packages.

Without uv, the assistant uses `python3`. Python ignores inline dependency declarations, so the assistant provides separate setup commands when packages are missing.

The [skill instructions](SKILL.md) include runnable examples for both cases. Reviews leave the script untouched. For changes, the assistant checks the result with disposable inputs and reports any verification limits.

## License

Copyright © 2026 Jim Chen.

Permission is granted to copy, distribute and/or modify Python Script Writer under the terms of the [GNU Free Documentation License](LICENSE), Version 1.3 or any later version published by the Free Software Foundation (`GFDL-1.3-or-later`), with no Invariant Sections, no Front-Cover Texts, and no Back-Cover Texts.
