# DXVK Sources & Versions

DXVK Manager lets you choose which DXVK build to install, and which version of it. This page explains the options.

## Sources

### Official (doitsujin/dxvk)

The original, upstream [[DXVK project](https://github.com/doitsujin/dxvk)](https://github.com/doitsujin/dxvk). This is the actively maintained, most widely tested build, and the right default for almost everyone. If you're not sure which to pick, pick this.

### GPLAsync (Ph42oN)

A community fork, [[dxvk-gplasync](https://gitlab.com/Ph42oN/dxvk-gplasync)](https://gitlab.com/Ph42oN/dxvk-gplasync), built on top of the official project with additional async patches applied more aggressively. Some users report smoother frame pacing in specific games with this fork, at the cost of it being less broadly tested than the official build.

> **Technical note:** GPLAsync is hosted on GitLab, not GitHub — DXVK Manager talks to GitLab's release API for this source, which is why version numbering and release cadence can look a bit different between the two dropdowns.

## Choosing a Version

By default, the **Version** dropdown is set to **Latest** — DXVK Manager will always fetch whichever release is newest at install time. The dropdown also lists the 10 most recent releases for whichever source you've selected, letting you pin to a specific version.

### Why pick a specific version instead of Latest?

- **Something broke after an update.** If a game worked fine on an older DXVK release and stopped working after upgrading, you can roll back to the version that worked while waiting for a fix upstream.
- **You're following a guide.** Some game-specific compatibility guides (PCGamingWiki, forum threads) recommend a specific DXVK version rather than whatever's newest.
- **You want reproducibility.** If you're comparing performance across DXVK versions, pinning lets you test consistently.

For everyone else, **Latest** is the right call — it gets you the newest fixes and improvements automatically.

## Switching Sources Later

Switching the Source dropdown doesn't uninstall anything automatically. If you've already installed DXVK from one source and want to switch, run **Restore Original DLLs** first, then install again with the new source selected.

## See Also

- [[Using DXVK Manager](https://claude.ai/chat/Using-DXVK-Manager)](Using-DXVK-Manager)
- [[Troubleshooting](https://claude.ai/chat/Troubleshooting)](Troubleshooting)