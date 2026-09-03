# Troubleshooting

## Game won't start after installing DXVK

Open DXVK Manager, select the same game folder, and click **Restore Original DLLs**. This removes the DXVK files and restores anything that was there before.

If the game still won't start after restoring, the problem likely isn't related to DXVK Manager — check the game's own crash logs or the [[PCGamingWiki](https://www.pcgamingwiki.com/)](https://www.pcgamingwiki.com) page for the game (there's a button for this in the app).

## Download fails / times out

- Check your internet connection
- If the game folder is inside `Program Files`, try running DXVK Manager **as Administrator** — Windows can silently block writes there otherwise
- A firewall or antivirus may be blocking outbound requests to GitHub or GitLab; temporarily disabling it (or adding an exception) can confirm this

## Wrong DirectX version detected

Some games don't ship a DirectX DLL that reveals their version until DXVK is already installed, which can confuse auto-detection. Use the **Override** dropdown on the Install tab to set it manually. Check PCGamingWiki for the game if you're not sure which version it uses.

## The wrong .exe got selected

If a game folder contains multiple `.exe` files (a launcher, a config tool, a crash reporter, and the actual game), DXVK Manager will show a picker dialog listing all of them with their file sizes. The real game executable is almost always the **largest** file in the list.

## "Uninstallation failed or no backup found"

This can happen if the `dxvk_backup` folder was deleted or moved manually after installing. Since the backup manifest is what tracks which files to remove, you may need to manually delete the DXVK DLLs (`d3d9.dll`, `d3d11.dll`, `dxgi.dll`, etc. — whichever apply to the game's DirectX version) from the game folder if this happens.

## The backup folder is empty

This is expected behavior, not a bug — if the game never had its own DirectX DLLs to begin with, there's nothing to back up. DXVK Manager still tracks exactly which files it installed via a manifest file inside the backup folder, so uninstalling still works correctly even with an empty-looking backup.

## The app's icon isn't showing correctly

If you built the app yourself from source and the icon shows as a generic default in the taskbar, make sure `icon.ico` is present in the project root before running `BUILD.bat` — the build script will warn you if it's missing.

## Update banner won't go away

Clicking the **✕** on the update notification dismisses it for the current session. It will reappear on the next launch until you actually update to the version it's pointing to.

## Still stuck?

Open an [[issue on GitHub](https://github.com/xRetr000/DXVK-Manager/issues)](https://github.com/xRetr000/DXVK-Manager/issues) with:

- What game you were trying to install DXVK for
- What you expected to happen vs what actually happened
- Any error message shown in the app's log panel

See [[Contributing](https://claude.ai/chat/Contributing)](Contributing) for more on filing a good bug report.