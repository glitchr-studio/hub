# Forge Hub — site and downloads

The public site of Forge Hub, the free desktop app for macOS, Windows and Linux:
**https://glitchr-studio.github.io/hub/**

- `index.html` is the page, served by GitHub Pages from `main`. It reads this repository's latest release through
  the GitHub API and lists its installers by system, the visitor's own first.
- The installers are this repository's **Releases**. They are published here automatically by the app's private
  repository: a `v*` tag there builds the bundles (macOS `.dmg`, Windows `.exe` and `.msi`, Linux `.AppImage`, `.deb`
  and `.rpm`) and creates the release here, with the token `HUB_RELEASE_TOKEN`.

The Unity package that opens the app from the editor (Tools ▸ Forge Hub) is public too:
[glitchr-forge/unity-hub](https://github.com/glitchr-forge/unity-hub).
