# Python 3.9 Environment in emp3r0r

The Python 3.9 environment is part of the `vaccine` package. It provides all the necessary components for running Python 3.9 scripts on target hosts. You can remove any unused binaries from `modules/vaccine` to keep `utils.tar.bz2` compact.

## Required Python Files

- `libs.tar.xz`
- `python3.9.tar.xz`
- `python3`

## Installation Check

### Step 1

If `vaccine` is not installed on a target, run:

```bash
use vaccine
run
```

to ensure it installs correctly.

### Step 2

In the shell pane, launch Python with `python`, then execute:

```python
import sys
sys.path
```

to verify the environment is functioning properly.

### Step 3

Alternatively, use the `py_info` module:

```bash
use py_info
```

This provides detailed information about the Python environment.

## Available Packages

The Python environment includes standard libraries and several pre-installed packages, such as:

- **appdirs**, **beautifulsoup4**, **CacheControl**, **mysql-connector-python**, **requests**, **urllib3**, and many others.

For a full list, refer to the section in the original content.

## Writing Python Modules for emp3r0r

### Handling Dependencies

Your modules may require additional packages beyond the built-in ones. For example, the `dockerscan` module requires external Python packages. However, using third-party libraries is discouraged unless necessary.

#### How to Install Additional Dependencies

If needed, use the following method to keep dependencies portable:

##### Step 1

Install packages into a local directory:

```bash
python -m pip install -t ./libs <package_name>
```

##### Step 2

Modify `sys.path` in your script to include the local directory:

```python
import os
import sys

libs = f"{os.getcwd()}/libs"
sys.path.insert(1, libs)

import pwn  # Example package
```

##### Step 3

Use `pip install` with Python version 3.9.7 (emp3r0r’s version) to avoid compatibility issues. Consider using [pyenv](https://github.com/pyenv/pyenv/) for version management.

#### Packaging Dependencies

Compress dependencies into a `.tar.xz` file:

```bash
tar --exclude="*.pyc" --exclude="__pycache__" -cJvpf libs.tar.xz libs
```

`libs.tar.xz` will be automatically unarchived when loading your module. Ensure the file names match exactly as in the `tar` command.

### Configuring User Options

If your module requires runtime parameters, define them in a `config.json` file:

#### Example `config.json`

```json
{
    "name": "Spring_Cloud_Gateway_RCE",
    "exec": "CVE-2022-22947.py",
    "platform": "Linux",
    "interactive": false,
    "author": "Axx8",
    "date": "2022-03-03",
    "comment": "CVE-2022-22947, see https://github.com/Axx8/CVE-2022-22947_Rce_Exp",
    "options": {
        "TARGET_URL": ["http://11.11.11.11:8080", "Target URL"],
        "CMD_EXEC": ["whoami", "Command to execute on target server"]
    }
}
```

#### Setting Options

To configure runtime variables:

```bash
set CMD_EXEC whoami
```

#### Receiving Options in Your Script

```python
import os

if __name__ == '__main__':
    url = os.environ['TARGET_URL']
    cmd = os.environ['CMD_EXEC']
    exec(url, cmd)  # Custom function to handle the command
```

### Executing Your Module

Each module requires an executable file, such as a Python script. The executable is launched by a shell wrapper (`start.sh`) using environment variables:

#### Example `start.sh`

```bash
TARGET_URL='http://127.0.0.1' CMD_EXEC='id -u' ./CVE-2022-22947.py
```

#### Handling Command-Line Arguments with Environment Variables

If your script needs to handle command-line arguments, use the following pattern:

```python
#!/usr/bin/env python
# Make sure to include the shebang!

import os
import sys

# If no command-line arguments are provided, read from the environment
if len(sys.argv) == 1:
    args = os.environ["ARGS"]
    cmd = f"{sys.argv[0]} {args}"
    os.system(cmd)
    sys.exit(0)

# Proceed with regular argument handling
print(f"Actual work with args: {sys.argv}")
```

This example shows how to dynamically rerun the script using arguments passed via environment variables.
