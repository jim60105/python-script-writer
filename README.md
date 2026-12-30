# Python Script Writer

**English** · [正體中文](README.zh.md)

Python Script Writer is an Agent Skill for writing and reviewing standalone Python 3 scripts. It guides a coding assistant toward a single `.py` file that can run outside its original repository.

## What travels with the script

Copying a script to another machine can leave its dependencies behind. The assistant checks what the target machine provides and gives the command to run the script there. When the standard library covers the task, there are no extra packages to install.

For third-party packages, the assistant records the requirements in a comment block inside the script using PEP 723. That keeps the package list with the code, so there is no separate requirements file to maintain.

The assistant prefers `uv run` when uv is available. uv reads the comments and prepares an environment for the script. The first run may need network access to download Python or packages.

Without uv, the assistant uses `python3`. Python ignores those comments, so the assistant checks the interpreter version and provides setup commands for a separate virtual environment if packages are missing. The script itself never installs packages.

## Copyright notices in new scripts

For a new personal script, the assistant uses a GPL-3.0-or-later header by default. An explicit license choice or a repository convention takes precedence. The assistant uses the author details supplied with the request and looks up missing fields in the destination's Git configuration. It asks for clarification if the identity is unclear. Existing notices stay intact.

## Changes and reviews

Before editing a script, the assistant checks how other programs call it. A change to the working directory can redirect a relative path to a different file. An extra message on standard output can break a caller that reads the result as data. The [skill instructions](SKILL.md) tell the assistant to preserve these behaviors unless the request changes them.

For reviews, the assistant reads the script without running or rewriting it. Each finding identifies where a failure occurs and which input triggers it, then suggests a fix.

## How the assistant checks a change

The assistant uses disposable inputs to check a successful run and a relevant failure. It chooses the runner before execution. Retrying a failed command with another interpreter could repeat a file change or send a second request. The assistant reports what it checked and what it could not verify safely.

When a test suite already exists or the request calls for tests, the assistant follows the [testing guide](references/testing.md). It targets at least 85% statement coverage of the script and reports when coverage could not be measured. The script runs without the test tools.

## Installation

With Node.js and npm installed, run this command from the project directory and select an assistant that supports Agent Skills:

```sh
npx skills add jim60105/python-script-writer
```

Add `-g` to install the skill across projects for the current account.

## License

Copyright © 2026 Jim Chen.

Permission is granted to copy, distribute and/or modify Python Script Writer, including its instructions, examples and testing guide, under the terms of the [GNU Free Documentation License](LICENSE), Version 1.3 or any later version published by the Free Software Foundation (`GFDL-1.3-or-later`), with no Invariant Sections, no Front-Cover Texts, and no Back-Cover Texts.
