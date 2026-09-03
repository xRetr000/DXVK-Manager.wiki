<html>
<body>
<!--StartFragment--><h1 dir="ltr">Contributing</h1>

<p dir="ltr">DXVK Manager is a small open-source project, and outside input genuinely shapes it — several existing features started as suggestions from users.</p>

<h2 dir="ltr">Reporting a Bug</h2>

<p dir="ltr">Open an <a href="https://github.com/xRetr000/DXVK-Manager/issues/new">issue</a> and include:</p>

<ul dir="ltr">
<li><strong>What you were doing</strong> — which game, which action (install/uninstall/config save)</li>
<li><strong>What you expected</strong> vs <strong>what actually happened</strong></li>
<li><strong>The log output</strong> from the app's log panel, if there was an error</li>
<li>Your Windows version, if relevant</li>
</ul>

<p dir="ltr">The more specific the report, the faster it can actually get fixed. "It doesn't work" is much harder to act on than "Installing on [game] with a 32-bit exe shows [error] in the log."</p>

<h2 dir="ltr">Suggesting a Feature</h2>

<p dir="ltr">Open an issue describing:</p>

<ul dir="ltr">
<li>What problem you're trying to solve (not just the feature itself — the underlying need helps find the best solution)</li>
<li>Any specific behavior you have in mind</li>
</ul>

<h2 dir="ltr">Contributing Code</h2>

<ol dir="ltr">
<li>Fork the repository</li>
<li>Create a branch for your change</li>
<li>Keep changes focused — one feature or fix per pull request is easier to review than several bundled together</li>
<li>Open a pull request describing what changed and why</li>
</ol>

<h2 dir="ltr">Project Structure (For Contributors)</h2>

<div dir="ltr" bis_skin_checked="1">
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

</div><!--EndFragment-->
</body>
</html>Contributing

DXVK Manager is a small open-source project, and outside input genuinely shapes it — several existing features started as suggestions from users.

Reporting a Bug

Open an [issue](https://github.com/xRetr000/DXVK-Manager/issues/new) and include:

What you were doing — which game, which action (install/uninstall/config save)
What you expected vs what actually happened
The log output from the app's log panel, if there was an error
Your Windows version, if relevant

The more specific the report, the faster it can actually get fixed. "It doesn't work" is much harder to act on than "Installing on [game] with a 32-bit exe shows [error] in the log."

Suggesting a Feature

Open an issue describing:

What problem you're trying to solve (not just the feature itself — the underlying need helps find the best solution)
Any specific behavior you have in mind
Contributing Code
Fork the repository
Create a branch for your change
Keep changes focused — one feature or fix per pull request is easier to review than several bundled together
Open a pull request describing what changed and why
Project Structure (For Contributors)
File	Responsibility
dxvk_manager.py	Core install/uninstall logic, entry point
gui.py	The PyQt6 interface
github_downloader.py	Fetches and extracts DXVK releases from GitHub/GitLab
file_manager.py	DLL copying, backup, and restore logic
exe_analyzer.py	Detects architecture and DirectX version from game executables
update_checker.py	Checks for newer app releases
constants.py	Shared constants (DLL mappings, app version)
logger.py	Installation history logging