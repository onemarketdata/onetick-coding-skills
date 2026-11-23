---
name: onetick-py-webapi-configuration
description: >-
  Install and configure onetick-py (onetick.py / otp) on the user's machine or remote server to connect
  to OneTick Cloud (WebAPI): Python/venv setup, `onetick-py[webapi]` install, persistent OTP_* config and
  credentials, first-run verification. Use for "set up / install / configure onetick-py", "connect otp to
  OneTick Cloud", missing `onetick.query_webapi`, or auth/connection errors on the first `otp.run`.
  Not for writing or debugging onetick-py queries — that is the `onetick-py-coding` skill.
---

# onetick-py WebAPI configuration

`onetick.py` (imported as `otp`) is the Python interface to OneTick, a high-performance tick
database for financial market data. For anything beyond configuring onetick-py for OneTick Cloud,
use the onetick-py-coding skill bundled in this plugin. Also consult it to clarify configuration-related APIs.

Goal: get the user from nothing to a working `otp.run(...)` against OneTick Cloud, with configuration persisted
in selected environment so it survives new shells and sessions.

This skill **changes** the user's machine or current working environment (installs packages, writes config).
Make your steps clear and ask for permission before making actions that may affect user's machine or
existing Python environment.

Ask the user only about major setup decisions (target environment, pip vs uv, where to persist config).

**Never** go ahead current step unless it finished, even if you think that this might cause problems.

## Secrets policy (apply to every step)

- **Never ask the user to paste any secrets into the chat** (like `OTP_CLIENT_SECRET`, etc.).
  Have the user type it into the config file themselves, or read it from a value they already exported.
  If you generate code, use placeholders instead of secrets and guide user how to set them up.
- Never echo, log, or print secrets. Mask secrets in any summary.
- Never write credentials into a project file that may be committed unless this clearly requested.
- Create any file that will hold credentials or credential placeholders with a shell command, 
  **never** with the Write/Edit tools, and never open it afterward with Read/Edit, unless credentials were moved 
  from the file to another file.

## Workflow

### 1. Inspect current setup

This is a read-only step, so no confirmation needed.

Detect current setup:

- OS and shell
- Check if there is active Python virtual environment.
- Check python version: onetick-py requires any Python version **not in the enf-of-life status**.
- Check if `onetick-py` is already installed: `python -m pip show onetick-py`.
- Check if `webapi` extra requirements are installed: `python -c "import onetick.query_webapi as otq"`.
- Check whether `OTP_*` variables or `OTP_DEFAULT_CONFIG_PATH` are already set — report only which are present,
  never their values.

### 2. Setup Python environment

- Skip this step if the user already has a virtual environment in which they need to install the `onetick-py`.
- Check if **Python 3.10+** available. If none is found and `uv` is available,
  `uv venv --python 3.12` can provision it. Otherwise, stop and ask the user to install Python 3.10+ —
  don't install system Python yourself.
- On Debian/Ubuntu `python3 -m venv` may fail until `python3-venv` is installed — tell the user.
- If neither `pip` nor `uv` are installed, ask user to install `pip`, provide a guide depending on their OS.
- Create new empty python virtual environment, do not delete or overwrite any existing or active one.
- Run all further commands with the venv interpreter by full path (`venv/bin/python`, `venv\Scripts\python.exe`) —
  shell activation does not persist between your commands. Give the user the activation command for their shell
  (PowerShell `venv\Scripts\Activate.ps1`, cmd `venv\Scripts\activate`, bash/zsh `source venv/bin/activate`).

### 3. Install

Install `onetick-py` with `webapi` extra. If `onetick-py` is installed but `onetick.query_webapi` is missing,
rerun the install command below — pip adds the missing extra. Do not use `--force-reinstall`:
it reinstalls all dependencies (pandas, numpy) and can break the user's environment.

All required packages are available on public PyPI; no extra package index is needed.

For environment with `pip`:
```bash
python -m pip install "onetick-py[webapi]"
```

With `uv` (plain venv; use `uv add "onetick-py[webapi]"` only in an existing or a new uv project):
```bash
uv pip install "onetick-py[webapi]"
```

Verify the installation with the venv interpreter:
```bash
python -c "import onetick.py as otp; print(otp.__version__)"
python -c "import onetick.query_webapi as otq"
```

### 4. Demo script

Demo `onetick-py` script for OneTick Cloud:
```python
import os
os.environ['OTP_WEBAPI'] = '1'
os.environ['OTP_HTTP_ADDRESS'] = 'https://rest.cloud.onetick.com'
os.environ['OTP_ACCESS_TOKEN_URL'] = 'https://cloud-auth.parent.onetick.com/realms/OMD/protocol/openid-connect/token'
os.environ['OTP_CLIENT_ID'] = '__FILL_IN__'
os.environ['OTP_CLIENT_SECRET'] = '__FILL_IN__'

os.environ['OTP_DEFAULT_TZ'] = 'America/New_York'

import onetick.py as otp


src = otp.DataSource(
    db='US_COMP_SAMPLE',
    tick_type='TRD',
    symbol='AAPL',
    schema_policy="manual",
    schema={"PRICE": float, "SIZE": int},
)

src = src.agg({'RESULT': otp.agg.vwap('PRICE', 'SIZE')}, bucket_interval=otp.Hour(1))
result = otp.run(src, start=otp.dt(2024, 3, 14, 10), end=otp.dt(2024, 3, 14, 17))
print(result)
```

Tell the user: `OTP_WEBAPI=1` must be set **before** `import onetick.py` in every script that sends
WebAPI requests (as in the demo above). It can be set only as an environment variable — it's not read
from the `OTP_DEFAULT_CONFIG_PATH` file. Without it, `onetick-py` uses a locally installed OneTick
distribution if one exists on the machine.

If you set up a fresh virtual environment or the project is empty, create this script in the project directory.
In an existing project, show it to the user instead.

This file contains credentials! Credentials are entered by the user, never by you. 
After writing demo script with placeholders, tell the user to open the file, 
replace both `__FILL_IN__` values for `OTP_CLIENT_ID` and `OTP_CLIENT_SECRET`
with the Client ID / Secret from https://www.onetick.com/cloud-services/ and save it.
Then **stop and wait** until they confirm in chat.

### 5. Verification

Check that the placeholders were replaced — without printing and returning values. 
Only search (`grep`, etc.) **by placeholders values**. Never `cat` full file content with credentials. 
Never `grep` with direct file lines output from the config file and never dump the environment.
If you need to check settings not related to credentials from demo script, **exclude secrets variables**
(like `OTP_CLIENT_SECRET`, etc.) before printing using `grep -v` or similar commands.

Run the demo script with the venv interpreter.

On auth error ask the user to re-check credentials.

### 6. Persist configuration and fill in access keys

`onetick-py` can read settings from the file named by the `OTP_DEFAULT_CONFIG_PATH` environment variable.
Priority: `otp.config` in code > environment variables > config file — so any `OTP_*` variable already
set in the environment (step 1) **overrides** the file; tell the user and ask to decide what to do.

Ask the user which option to use:

- **A. Keep them in the script** — don't change anything, setup is completed. 
  - Warn user that credentials are stored in the script, and it should not be commited.
- **B. User-level** — works for all projects and venvs for current user.
  - Create the directory and the file in the user's home: `~/.onetick/otp_config` (Linux/macOS, then `chmod 600`),
    `%USERPROFILE%\.onetick\otp_config` (Windows).
  - Set `OTP_DEFAULT_CONFIG_PATH` as a persistent user variable:
    Windows (PowerShell) `setx OTP_DEFAULT_CONFIG_PATH "$env:USERPROFILE\.onetick\otp_config"`;
    Linux/macOS — append `export OTP_DEFAULT_CONFIG_PATH="$HOME/.onetick/otp_config"` to `~/.zshrc`
    (macOS default) or `~/.bashrc`. New terminals / IDEs must be restarted to see it.
- **C. Project-local** — config lives next to the code.
  - Create `otp_config` in the current directory and add it to `.gitignore` first (it will hold secrets).
  - Set the path in the script before importing onetick-py, relative to the script, not the cwd:
    ```python
    import os
    from pathlib import Path
    os.environ['OTP_DEFAULT_CONFIG_PATH'] = str(Path(__file__).parent / 'otp_config')
    ```

If `OTP_DEFAULT_CONFIG_PATH` is already set and the file exists, don't overwrite it — add only the
missing keys (check key names, not values).

Config file example contents — non-secret values filled in, credentials as placeholders:
```
OTP_HTTP_ADDRESS=https://rest.cloud.onetick.com
OTP_ACCESS_TOKEN_URL=https://cloud-auth.parent.onetick.com/realms/OMD/protocol/openid-connect/token
OTP_CLIENT_ID=__FILL_IN__
OTP_CLIENT_SECRET=__FILL_IN__
```

If user selected option B or C: copy config variables values to the config file from the demo script.
Don't output credentials while copying: use commands which don't expose them to the console.
Remove `os.env` lines with copied config variables from the demo script.

If user wants to use Jupyter: `__file__` is undefined, for option C use an absolute path to `otp_config`. 
Option B works as is (restart the Jupyter server after setting the variable).

## Additional docs

Ground truth for every package name, extra, variable, and URL below is the bundled `onetick-py` docs:
- [Other installation options](../onetick-py-coding/reference/docs/static/installation/pip.md)
  (proxy, offline install, OneTick pip server)
- [Getting started → Authentication with OneTick Cloud](../onetick-py-coding/reference/docs/static/getting_started/root.md)
- [Configuration parameters](../onetick-py-coding/reference/docs/static/configuration/configuration.md)
  and [`otp.config`](../onetick-py-coding/reference/docs/api/config.md) (config file, priority order)
