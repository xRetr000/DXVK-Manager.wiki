# Contributing

DXVK Manager is a small open-source project, and outside input genuinely shapes it — several existing features started as suggestions from users.

## Reporting a Bug

Open an [issue](https://github.com/xRetr000/DXVK-Manager/issues/new) and include:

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

By contributing, you agree that your contributions will be licensed under the same [Apache 2.0 license](https://github.com/xRetr000/DXVK-Manager/blob/main/LICENSE) as the rest of the project.
