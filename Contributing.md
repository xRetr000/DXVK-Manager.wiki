<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Contributing</h1>
<p>DXVK Manager is a small open-source project, and outside input genuinely shapes it — several existing features started as suggestions from users.</p>
<h2>Reporting a Bug</h2>
<p>Open an <a href="https://github.com/xRetr000/DXVK-Manager/issues/new">issue</a> and include:</p>
<ul>
<li><strong>What you were doing</strong> — which game, which action (install/uninstall/config save)</li>
<li><strong>What you expected</strong> vs <strong>what actually happened</strong></li>
<li><strong>The log output</strong> from the app's log panel, if there was an error</li>
<li>Your Windows version, if relevant</li>
</ul>
<p>The more specific the report, the faster it can actually get fixed. "It doesn't work" is much harder to act on than "Installing on [game] with a 32-bit exe shows [error] in the log."</p>
<h2>Suggesting a Feature</h2>
<p>Open an issue describing:</p>
<ul>
<li>What problem you're trying to solve (not just the feature itself — the underlying need helps find the best solution)</li>
<li>Any specific behavior you have in mind</li>
</ul>
<h2>Contributing Code</h2>
<ol>
<li>Fork the repository</li>
<li>Create a branch for your change</li>
<li>Keep changes focused — one feature or fix per pull request is easier to review than several bundled together</li>
<li>Open a pull request describing what changed and why</li>
</ol>
<h2>Project Structure (For Contributors)</h2>

File | Responsibility
-- | --
dxvk_manager.py | Core install/uninstall logic, entry point
gui.py | The PyQt6 interface
github_downloader.py | Fetches and extracts DXVK releases from GitHub/GitLab
file_manager.py | DLL copying, backup, and restore logic
exe_analyzer.py | Detects architecture and DirectX version from game executables
update_checker.py | Checks for newer app releases
constants.py | Shared constants (DLL mappings, app version)
logger.py | Installation history logging


<h2>License</h2>
<p>By contributing, you agree that your contributions will be licensed under the same <a href="https://github.com/xRetr000/DXVK-Manager/blob/main/LICENSE">Apache 2.0 license</a> as the rest of the project.</p></body></html><!--EndFragment-->
</body>
</html># Contributing

DXVK Manager is a small open-source project, and outside input genuinely shapes it — several existing features started as suggestions from users.

## Reporting a Bug

Open an [[issue](https://github.com/xRetr000/DXVK-Manager/issues/new)](https://github.com/xRetr000/DXVK-Manager/issues/new) and include:

- **What you were doing** — which game, which action (install/uninstall/config save)
- **What you expected** vs **what actually happened**
- **The log output** from the app's log panel, if there was an error
- Your Windows version, if relevant

The more specific the report, the faster it can actually get fixed. "It doesn't work" is much harder to act on than "Installing on [game] with a 32-bit exe shows [error] in the log."

## Suggesting a Feature

Open an issue describing:

- What problem you're trying to solve (not just the feature itself — the underlying need helps find the best solution)
- Any specific behavior you have in mind

## Contributing Code

1. Fork the repository
2. Create a branch for your change
3. Keep changes focused — one feature or fix per pull request is easier to review than several bundled together
4. Open a pull request describing what changed and why

## Project Structure (For Contributors)

| File | Responsibility |
|---|---|
| `dxvk_manager.py` | Core install/uninstall logic, entry point |
| `gui.py` | The PyQt6 interface |
| `github_downloader.py` | Fetches and extracts DXVK releases from GitHub/GitLab |
| `file_manager.py` | DLL copying, backup, and restore logic |
| `exe_analyzer.py` | Detects architecture and DirectX version from game executables |
| `update_checker.py` | Checks for newer app releases |
| `constants.py` | Shared constants (DLL mappings, app version) |
| `logger.py` | Installation history logging |

## License

By contributing, you agree that your contributions will be licensed under the same [[Apache 2.0 license](https://github.com/xRetr000/DXVK-Manager/blob/main/LICENSE)](https://github.com/xRetr000/DXVK-Manager/blob/main/LICENSE) as the rest of the project.