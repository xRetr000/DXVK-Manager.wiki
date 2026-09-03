# DXVK Manager Wiki

Welcome to the official wiki for **DXVK Manager** — a Windows GUI tool that installs, configures, and manages [DXVK](https://github.com/doitsujin/dxvk) for your games, without ever needing to touch a terminal or manually copy DLLs.

## What is DXVK Manager?

DXVK translates Direct3D 9/10/11 calls to Vulkan, often improving performance and fixing compatibility issues in older games — especially on modern GPUs and non-NVIDIA hardware. Installing it manually means figuring out your game's architecture, finding the right DLLs, and copying them into the correct folder by hand.

DXVK Manager automates all of that:

- Detects your game's architecture (32-bit / 64-bit) and DirectX version automatically
- Downloads DXVK for you — official builds or the GPLAsync fork, latest or a specific version
- Installs the right DLLs to the right place
- Backs up your original files first, every time, with no way to skip it
- Lets you tune DXVK's behavior (HUD, async compilation, frame cap, VRAM limits, and more) from a GUI
- Restores everything cleanly if you ever want to uninstall

## Quick Links

| Page | What's in it |
|---|---|
| [Installation](Installation) | Download the app, or build it from source |
| [Using DXVK Manager](Using-DXVK-Manager) | Walkthrough of installing and uninstalling DXVK |
| [Config Editor Guide](Config-Editor-Guide) | Every dxvk.conf option explained |
| [DXVK Sources & Versions](DXVK-Sources-and-Versions) | Official vs GPLAsync, and picking a specific release |
| [Troubleshooting](Troubleshooting) | Fixes for common problems |
| [FAQ](FAQ) | Quick answers to common questions |
| [Contributing](Contributing) | How to report bugs or suggest features |

## Project Links

- [Source code](https://github.com/xRetr000/DXVK-Manager)
- [Latest release](https://github.com/xRetr000/DXVK-Manager/releases/latest)
- [Report an issue](https://github.com/xRetr000/DXVK-Manager/issues)

---

DXVK Manager is open source under the Apache 2.0 license. DXVK itself is licensed under zlib/libpng.
