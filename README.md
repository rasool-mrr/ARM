# ARM

🌐 **English** | [فارسی](README.fa.md)

**ARM** stands for **Account Record Manager**.

A small desktop GUI (Python + [CustomTkinter](https://github.com/TomSchimansky/CustomTkinter)) for Windows that wraps the `windscribe-cli` command line tool. It keeps a list of account credentials, logs them in with one click, and can reset the local state the Windscribe client stores in the current user's registry.

## Download

Grab the latest build from the [Releases page](../../releases/latest), or use the direct links:

| Platform | Download |
|---|---|
| Windows 10/11 | [ARM-windows.exe](../../releases/latest/download/ARM-windows.exe) |
| Linux | [ARM-linux.tar.gz](../../releases/latest/download/ARM-linux.tar.gz) |
| macOS | [ARM-macos.zip](../../releases/latest/download/ARM-macos.zip) |

> **Windows is the supported platform.** ARM relies on Windows tools (`reg`, `tasklist`, `taskkill`, `sc`) and on `windscribe-cli.exe`, so on Linux and macOS the window opens but Clean and Open will not work.
>
> **The builds are not code-signed.** Windows SmartScreen may show a warning: click **More info → Run anyway**. On macOS, right-click the app and choose **Open**. Some antivirus tools flag PyInstaller executables as suspicious (false positives are common); if you prefer, run from source as described below. The Windows build asks for administrator rights on start, which Clean needs to stop Windscribe's service.

## Features

- **Pick the CLI folder** – select the folder containing `windscribe-cli.exe`; the path is remembered and shown with a green/red status dot.
- **Open** – starts the Windscribe app (and its Windows service) if it is closed.
- **Clean** – quits Windscribe and all related background processes, then deletes the two registry keys listed below.
- **Logout** – runs `windscribe-cli logout`.
- **Accounts list** – add or remove as many rows as you like (user / password / email). Every change is saved immediately.
- **Login** – per-row button that logs that account in through `windscribe-cli`.
- **Output panel** – shows every command that was run and what it printed.

## What "Clean" does

In order:

1. Stops the `WindscribeService` Windows service.
2. Force-quits every running process whose name contains `windscribe`, `wsappcontrol` or `wstunnel`.
3. Runs, with a 2 second pause between the two commands:

```bat
reg delete "HKCU\Software\Microsoft\Windows\CurrentVersion\NetControlPort" /f
reg delete "HKCU\Software\Windscribe\Windscribe2" /f
```

These are keys under `HKEY_CURRENT_USER`, i.e. only the current user's settings are touched. Windscribe will behave like a fresh install the next time it starts (settings and login state for that user are gone).

## Run from source

### Requirements

- Windows 10/11
- Python 3.9+
- The Windscribe desktop app installed (provides `windscribe-cli.exe` and `Windscribe.exe`)

```bash
pip install -r requirements.txt
```

### Usage

```bash
python arm_ctk.py
```

1. Click **windscribe-cli** and select the Windscribe install folder (default: `C:\Program Files\Windscribe`).
2. Fill in the account rows with **＋ Add account** and press **Login** on the one you want.
3. Use **Clean**, **Logout** and **Open** as needed.

> **Run as administrator for Clean.** The Windscribe service and some of its processes are protected, so stopping them normally requires an elevated terminal. Without it, the registry keys are still deleted, but the output panel will warn that processes are still running.

## Login command

ARM first tries `windscribe-cli login <user> <password>`. If that exits with an error it retries by feeding the username and password to the interactive prompts. If your version of the CLI expects different arguments, edit `_login` in `arm_ctk.py`.

## Data and security

Accounts and the CLI folder are stored in **plain text** in `arm_data.json`, next to the script. The file is listed in `.gitignore` – **never commit or share it**. If you want something safer, swap the storage for the Windows Credential Manager (e.g. the `keyring` package).

## Disclaimer

Published for research and educational purposes — documenting how a client-side detection mechanism stores state on your own machine, and how to inspect and reset it. Complying with Windscribe's Terms of Service is your responsibility. Not affiliated with or endorsed by Windscribe. No warranty; use at your own risk.
