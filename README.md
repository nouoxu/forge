# Forge (天工)

[![CI](https://github.com/nouoxu/forge/actions/workflows/ci.yml/badge.svg)](https://github.com/nouoxu/forge/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/nouoxu/forge)](https://github.com/nouoxu/forge/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-orange.svg)](LICENSE)
[![Website](https://img.shields.io/badge/website-forge.xulang.org-FB923C)](https://forge.xulang.org)

English | [简体中文](README.zh-CN.md) | [Website](https://forge.xulang.org) | [Releases](https://github.com/nouoxu/forge/releases/latest)

**Forge** (`org.xulang.forge`, Chinese brand **天工**) is a fast, lightweight code and text editor for macOS, Linux, Windows, and XUOS — built for everyday programming, writing notes, and opening huge log files smoothly without heavy startup times or bloated memory usage. Part of the [Xu Ecosystem](https://xulang.org/ecosystem/).

> Academic papers, protocols, and standards acknowledgments: see [REFERENCES.md](REFERENCES.md).

## What It's For & Key Benefits

- **Instant startup & smooth on huge files**: Opens everyday scripts, notes, and 100,000-line log files immediately, with low memory usage and responsive scrolling.
- **Ready for 30+ languages**: Built-in syntax highlighting (including code blocks inside Markdown), smart bracket matching, auto-indent, comment toggling, and accurate alignment for Chinese, Japanese, and English text.
- **Comfortable everyday editing**: Multi-cursor editing, undo/redo, quick file open (`Cmd+P`), fuzzy command palette (`Cmd+Shift+P`), case-sensitive / whole-word search, Replace All, recursive project search, and UTF-8 / GBK encoding support.
- **Productive multi-tab workspace**: Split-pane editing, collapsible Output/Problems panel with click-to-jump diagnostics, optional code minimap, and built-in code check/format/run support for Xu projects.
- **Make it look the way you want**: 10 built-in themes plus 3 starter custom skins and a visual **Skin Studio** with custom wallpapers, corner radius, fonts, and live reload.
- **Works everywhere, stays up to date**: Native desktop app on macOS, Windows, Linux, and XUOS, built-in `en-US` / `zh-CN` / `ja-JP` UI, and safe one-click updates with rollback.

## Skin Customization (`.skin.xun`)

Forge ships with 10 built-in skins plus 3 example custom skins in [`skins/`](skins/) (`sakura-glass.skin.xun`, `cyber-amber.skin.xun`, `aurora-grid.skin.xun`). Click the active skin pill in the titlebar (or the palette toolbar icon) to open the **Skin Studio** (docked side-by-side by default, or toggle pin to float):

- **Presets**: Browse built-in and user-discovered skins via 2×4 miniature IDE preview cards, toggle **Lock Style** to mix-and-match palettes without overwriting your geometry/surface settings, rename/save/clone/delete custom skins, or open `.skin.xun` directly for live `Cmd+S` hot-reload
- **Palette**: Edit all **24 semantic color tokens** (`Chrome` / `Editor` / `Syntax`, 8 each) using dual **HSL** (true 360° rainbow Hue bar) / **RGB** sliders, `#RRGGBB` hex input, **32-step Undo/Redo**, 1-click **Harmonize**, and **Invert** (Dark ↔ Light)
- **Surface**: Switch backdrop styles (`Solid`, `Gradient`, `Dots`, `Grid`, or custom **PNG Wallpaper** via `#image/png`), tune continuous **Strength (`0–100%`)** and **Corner Radius (`0–14px`)** sliders, choose gutter (`Normal`, `Minimal`, `Accent`) & scrollbar (`Pill`, `Thin`, `Classic`, `Hidden`) styles, flip **Sidebar Left / Right**, toggle **Docked / Floating** Studio, and load custom `.ttf` fonts via `[typography]`

CLI helpers:

```bash
./build/forge --list-skins
./build/forge --skin skins/aurora-grid.skin.xun --sidebar-side right --chrome compact main.xu
./build/forge --generate-skin "#8B5CF6" --bg-style dots --bg-strength 55 main.xu
./build/forge --skin-studio --skin-tab palette main.xu
./build/forge --skin tokyo-night --export-skin my-skin.skin.xun
./build/forge self-update --check          # Check GitHub Releases (or --url <mirror>)
./build/forge self-update                  # SHA-256 verified atomic self-update
./build/forge self-update --rollback       # Restore previous binary / .app backup
./build/forge --updates                    # Open Studio Drawer on Updates tab
```

## Desktop App Installation & Launch

Install **Forge** as a native desktop app and launch directly from **Launchpad / Spotlight / `/Applications` / Finder "Open With"** (macOS), **double-click `forge.exe`** with zero console popup (Windows `WINDOWS_GUI`), or your desktop **Application Menu** (Linux):

- **macOS (recommended)**:
  ```bash
  brew install --cask nouoxu/tap/forge
  ```
  Or download `Forge-*-macos-*.dmg` / `Forge-*-macos-*.pkg` (or `forge-*-macos-*-app.tar.gz`) from [GitHub Releases](https://github.com/nouoxu/forge/releases/latest). To build & install locally: `make install-app` (installs `/Applications/Forge.app` with `Forge.icns` and file associations).
- **Windows (`x64` / `arm64`)**: Download `Forge-*-windows-*-setup.exe` (native `xu setup` / `XUPACK02` installer with Start Menu shortcut, `PATH` registration, and Add/Remove Programs uninstaller), or use portable `forge-*-windows-*.zip` (includes `forge.exe` with `IMAGE_SUBSYSTEM_WINDOWS_GUI` plus `install-windows.ps1` / `uninstall-windows.ps1`).
- **Linux (`x64` / `arm64` / `riscv64` / `loongarch64`)**: Download `forge-*-linux-*.tar.gz`, extract, and run `./install-desktop.sh` to install `forge.svg` and `forge.desktop`.
- **XUOS (`x64` / `arm64`)**: Download `forge-*-xuos-*.tar.gz` (`.xex` + `manifest.xun`).

For full artifact tables and checksums, visit [forge.xulang.org/install/](https://forge.xulang.org/install/).

## Build & Verification

```bash
make build              # Build host binary: build/forge
make install-app        # Build & install /Applications/Forge.app on macOS
make test               # Run editor, workbench, and large-file perf suites
make bench              # Build & run native large-file efficiency benchmarks
make smoke              # Run headless smoke test & CLI --check / --fmt checks
make screenshot         # Export build/screenshot.png
make check              # Typecheck all 10 targets
make verify-standalone  # Isolated /tmp zero-coupling 10-target check
make xuos-x64 xuos-arm64
python3 scripts/check_layering.py
python3 scripts/check_version.py
```

## Contributing & License

Contributions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

MIT License — see [LICENSE](LICENSE). Bundled fonts in `assets/` are licensed under SIL OFL 1.1 / Apache 2.0 (see [assets/FONT_LICENSE.txt](assets/FONT_LICENSE.txt)).
