# FAQ

**Is DXVK Manager free?**
Yes, completely free and open source under the Apache 2.0 license.

**Does it work on Linux?**
No, and it's not planned. If you're on Linux, you don't need this tool — Proton, Lutris, and Steam all handle DXVK automatically, and do it better than a dedicated GUI tool would. See the note on the [[project README](https://github.com/xRetr000/DXVK-Manager)](https://github.com/xRetr000/DXVK-Manager) for more.

**Will this get me banned in multiplayer games?**
DXVK itself is widely used and generally considered safe — it's a graphics API translation layer, not a cheat or memory-modifying tool. That said, some anti-cheat systems are stricter than others, and this project can't make guarantees about every game's policy. If you're unsure about a specific game, check its community or PCGamingWiki page before installing.

**Does DXVK Manager modify my game files permanently?**
No. It only adds a handful of DLL files to the game folder (and optionally a `dxvk.conf`). The original files are always backed up first, and uninstalling restores everything exactly as it was.

**Do I need administrator privileges to use this?**
Not usually. You only need to run as Administrator if your game is installed inside `Program Files`, since Windows restricts write access there by default.

**What's the difference between the Official and GPLAsync sources?**
See [[DXVK Sources & Versions](https://claude.ai/chat/DXVK-Sources-and-Versions)](DXVK-Sources-and-Versions) for the full explanation.

**Can I use this with games installed via Steam, Epic, GOG, etc?**
Yes — DXVK Manager works with any game folder on your filesystem, regardless of which launcher installed it.

**Why does the app need to download anything? Can't it come bundled?**
Bundling every DXVK version would make the app huge and immediately out of date. Downloading on demand means you always get access to the latest release (or any past release you choose) without waiting on the app itself to be updated.

**I found a bug. Where do I report it?**
Open an [[issue on GitHub](https://github.com/xRetr000/DXVK-Manager/issues)](https://github.com/xRetr000/DXVK-Manager/issues) — see [[Contributing](https://claude.ai/chat/Contributing)](Contributing) for what to include.

**Can I suggest a feature?**
Absolutely — several existing features (the Config Editor, the executable picker, PCGamingWiki integration) came directly from user suggestions. Open an issue describing what you'd like to see.