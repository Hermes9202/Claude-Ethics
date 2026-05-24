# Python Rules

## Executable path

<!-- Replace with the full path to the correct Python on this machine -->
<!-- Example: C:\ProgramData\miniconda3\envs\myenv\python.exe -->
<!-- Example: /usr/local/bin/python3.11 -->

PYTHON_PATH=

Never use bare `python` or `python3` — always use the full path above.

## Virtual environment / conda

- Environment name:
- How to activate (if running interactively):

## Running scripts

```
# Correct way to run a script
<PYTHON_PATH> path/to/script.py

# Correct way to install a package
<PYTHON_PATH> -m pip install package_name
```

## Key packages and versions

<!-- List any pinned dependencies that must not change -->
<!-- e.g. openai==1.57.4 -->
-

## Scripts the user prefers to run manually

<!-- Some scripts are long-running, expensive, or risky enough that the user -->
<!-- wants to trigger them themselves rather than having Claude run them -->
-
