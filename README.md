# Tml [![Dependency Graph](https://github.com/OpenDuck-Research/Tml/actions/workflows/dependabot/update-graph/badge.svg)](https://github.com/OpenDuck-Research/Tml/actions/workflows/dependabot/update-graph)                            [![CodeQL](https://github.com/OpenDuck-Research/Tml/actions/workflows/github-code-scanning/codeql/badge.svg)](https://github.com/OpenDuck-Research/Tml/actions/workflows/github-code-scanning/codeql)                                                            [![CodeQL - Code Quality](https://github.com/OpenDuck-Research/Tml/actions/workflows/github-code-quality/codeql/badge.svg)](https://github.com/OpenDuck-Research/Tml/actions/workflows/github-code-quality/codeql)   
[Tor Browser](https://www.torproject.org), [Mullvad Browser](https://mullvad.net/en/browser), and [LibreWolf](https://librewolf.net).
## Features
- **GPG Verification**: Every download verified against pinned GPG fingerprints in an isolated keyring
  
- **Zero-Trust Installation**: Failed verifications are deleted immediately; nothing unverified is installed
- **Native Integration**: Each browser gets its own app menu entry—no launcher overlay
- **Profile Preservation**: Browser profiles preserved across reinstalls and updates
- **Optional AppArmor**: Per-browser security confinement on demand
- **On-Demand Updates**: Check for updates when you want—never automatic
- **Only official sources**: No Mirror or third-party mirrors
 ![Tml screenshot](/screenshot.png)

## Quick Start

```bash
git clone https://github.com/OpenDuck-Research/Tml.git
cd Tml/packaging/flatpak && flatpak-builder  --user  --install --install-deps-from=flathub \
  build-dir org.tml.Tml.yml
```

## Uninstall

```
flatpak remove Tml
```

## Get it from Release ##

[![Download from GitHub Releases](https://img.shields.io/badge/Download-GitHub%20Releases-blue?logo=github)](https://github.com/OpenDuck-Research/Tml/releases/latest)



## Documentation

- **[DEVELOPMENT.md](./DEVELOPMENT.md)** — Installation details, security model, troubleshooting, and contributing guidelines
- **[LICENSE](./LICENSE)** — MIT License

## Disclaimer

Tml is an independent project not affiliated with, endorsed by, or sponsored by the Tor Project, Mullvad, or LibreWolf. "Tor", "Mullvad", and "LibreWolf" are trademarks of their respective projects.
