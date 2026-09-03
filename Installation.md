# Installation

There are two ways to get DXVK Manager running: download the prebuilt executable (recommended for almost everyone), or build it from source.

## Option 1 — Download the Executable (Recommended)

1. Go to the [[Releases page](https://github.com/xRetr000/DXVK-Manager/releases/latest)](https://github.com/xRetr000/DXVK-Manager/releases/latest)
2. Download `DXVK_Manager.exe` from the **Assets** section of the latest release
3. Double-click it to run

No Python installation, no dependencies, no setup steps. It's a single standalone `.exe`.

### One-Line Install (PowerShell)

If you'd rather install it from the terminal:

```powershell
irm https://raw.githubusercontent.com/xRetr000/DXVK-Manager/main/install.ps1 | iex
```

This downloads the latest release automatically, saves it to `%LOCALAPPDATA%\DXVKManager`, creates a Start Menu shortcut, and launches it.

> **Note:** Only run one-line installers from sources you trust. This one is safe to inspect — [[read the script here](https://github.com/xRetr000/DXVK-Manager/blob/main/install.ps1)](https://github.com/xRetr000/DXVK-Manager/blob/main/install.ps1) before running it if you want to verify what it does first.

## Option 2 — Build From Source

Useful if you want to modify the code, contribute, or just prefer running from Python directly.

### Requirements

- Python 3.7 or newer
- Windows (the tool is Windows-only — see the [[FAQ](https://claude.ai/chat/FAQ)](FAQ) for why)

### Steps

```bash
git clone https://github.com/xRetr000/DXVK-Manager.git
cd DXVK-Manager
pip install -r requirements.txt
python dxvk_manager.py
```

### Building Your Own .exe

If you want to package it into a standalone executable yourself:

```bash
BUILD.bat
```

This runs `build_executable.py`, which wraps PyInstaller with the correct settings (icon, hidden imports, etc.) already configured. The output lands in the `dist/` folder.

## Next Steps

Once it's running, head to [[Using DXVK Manager](https://claude.ai/chat/Using-DXVK-Manager)](Using-DXVK-Manager) for a full walkthrough.