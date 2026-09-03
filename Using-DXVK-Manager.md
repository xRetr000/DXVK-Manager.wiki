# Using DXVK Manager

This page walks through the Install tab from top to bottom — everything you need for a normal install or uninstall.

## 1. Select Your Game Folder

Click **Browse...** and pick the folder containing your game's main `.exe` file — usually the same folder as the game's shortcut points to, not the Steam/Epic root install directory.

If the folder contains more than one `.exe` file (common with games that ship a launcher, config tool, or crash reporter alongside the actual game), a picker dialog appears showing every executable found, along with its file size. The main game executable is almost always the largest file — pick that one.

## 2. Check Detection Results

Once a folder is selected, DXVK Manager automatically detects:

- **Architecture** — 32-bit or 64-bit, read directly from the executable's PE header
- **DirectX Version** — inferred from which DirectX DLLs already exist in the folder

If either is wrong (some games don't ship the DLL that would normally reveal their DirectX version), use the **Override** dropdown to set the correct DirectX version manually. When in doubt, check [[PCGamingWiki](https://www.pcgamingwiki.com/)](https://www.pcgamingwiki.com) for the game — there's a button for that right in the app.

## 3. Choose Your DXVK Source & Version

See [[DXVK Sources & Versions](https://claude.ai/chat/DXVK-Sources-and-Versions)](DXVK-Sources-and-Versions) for the full breakdown. Short version: pick **Official** unless you specifically want GPLAsync's build, and leave the version on **Latest** unless you're troubleshooting a regression.

## 4. Install

Hit **Install DXVK**. You'll get a confirmation dialog summarizing exactly what's about to happen — review it, make sure the game isn't currently running, and confirm.

Behind the scenes, DXVK Manager:

1. Downloads the selected DXVK release
2. Backs up any existing DirectX DLLs in the game folder (and records a manifest of what's about to be installed, even if there was nothing to back up)
3. Copies the DXVK DLLs into place

The log panel on the right shows every step in real time.

## 5. Uninstalling

Select the same game folder again and click **Restore Original DLLs**. This:

1. Deletes the DXVK DLLs that were installed
2. Restores your original DirectX DLLs from backup, if any existed
3. Removes the backup folder

This works cleanly even for games that never had their own DirectX DLLs to begin with — DXVK Manager tracks exactly what it installed, not just what it backed up.

## Safety Notes

- Backup is **always on** — there's no way to disable it. This is intentional; it's what makes uninstalling safe.
- Always close the game before installing or uninstalling. Files that are in use can't be replaced.
- If a game folder lives inside `Program Files`, you may need to run DXVK Manager as Administrator — Windows restricts write access there by default.

## Next Steps

- [[Config Editor Guide](https://claude.ai/chat/Config-Editor-Guide)](Config-Editor-Guide) — tune DXVK's runtime behavior
- [[Troubleshooting](https://claude.ai/chat/Troubleshooting)](Troubleshooting) — if something didn't go as expected