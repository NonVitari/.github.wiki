# NonVitari - Versioning & Release Guide

We use **Semantic Versioning (SemVer)** combined with GitHub Tags and Releases to track and archive stable versions of our game.

---

## 1. Semantic Versioning Format

All stable versions merged into the `main` branch must follow the `vMAJOR.MINOR.PATCH` format:

```text
 v1.2.3
 │ │ │
 │ │ └─── PATCH: Bug fixes / Hotfixes (e.g., v1.2.1)
 │ └───── MINOR: New content / Subsystems / Features (e.g., v1.3.0)
 └─────── MAJOR: Major milestones / Alpha / Beta / Full Release (e.g., v2.0.0)
```

- PATCH (+0.0.1): Backward-compatible bug fixes or quick patches.
- MINOR (+0.1.0): New features, mechanics, or content added to development and moved to main.
- MAJOR (+1.0.0): Major milestones (e.g., moving from Prototype to Alpha, Alpha to Beta, or Commercial Launch).

## 2. Creating Tags & Releases on GitHub

Every time development is successfully merged into main, a new Release must be generated through the GitHub web interface:

- Go to the repository on GitHub and click on Releases (on the right sidebar).
- Click Draft a new release.
- Click Choose a tag, type the new version (e.g., v0.1.0), and ensure the target branch is set to main.
- Give the release a title (e.g., Alpha 0.1.0 - Core Mechanics Update).

## 3. Changelog & Build Assets

Every official release requires two mandatory elements before publishing:

A. The Changelog (Release Notes)
- Click the Generate release notes button.
- GitHub will automatically compile all the commit messages since the last release.

> [!NOTE]
> Because we enforce Conventional Commits, this will automatically group your changes beautifully by Features, Bug Fixes, and Refactors.

B. Compilation Binaries (The Game Executables)
- Do not commit game builds into the Git history.
- Instead, compile the stable executable from Unity (Windows .exe, Linux build, or Android .apk).
- Compress the build into a .zip or .rar file.
- Drag and drop the compressed file into the Attach binaries section at the bottom of the release page.

Click Publish release. The team, artists, and testers can now download and play the exact version whenever needed.