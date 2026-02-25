# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This repository contains a **Windows desktop provisioning script** — a batch file (`InstallApps.bat`) that automates installing 7-Zip, Microsoft Teams, and Google Chrome on a fresh Windows machine, along with a helper executable (`SetDefaultBrowser.exe`) for setting Chrome as the default browser.

### Repository contents

| File | Description |
|---|---|
| `InstallApps.bat` | Windows batch script: installs apps, handles UAC elevation, reboots between phases |
| `SetDefaultBrowser.exe` | PE32 Windows console executable for setting the default browser |

### Development environment notes

- **Platform**: This is a Windows-only project. The `.bat` script and `.exe` binary cannot execute on Linux.
- **Dependencies**: None. There is no package manager, no build system, and no dependency files.
- **Tests**: No automated tests exist in this repository.
- **Linting**: No linting tools are configured. There are no standard Linux-compatible linters for Windows batch files.
- **Build**: No build step. The `.exe` is a precompiled binary committed directly to the repo.

### What you can do on Linux

- Read and review the batch script syntax.
- Use `file` command to verify file types (`file InstallApps.bat SetDefaultBrowser.exe`).
- Edit `InstallApps.bat` as a text file (ASCII with CRLF line endings — preserve CRLF when editing).
- Validate that the batch script structure (labels, gotos, flow) is logically correct via code review.

### Important caveats

- The batch file uses CRLF line endings. Any edits must preserve CRLF (`\r\n`) to maintain Windows compatibility.
- `SetDefaultBrowser.exe` is a binary; do not attempt to modify it.
- The script expects `C:\chrome_installer.exe` to be pre-placed on the target Windows machine.
- The script modifies Windows registry keys and triggers system reboots — it is designed for fresh Windows provisioning only.
