# Forge (天工)

[![CI](https://github.com/nouoxu/forge/actions/workflows/ci.yml/badge.svg)](https://github.com/nouoxu/forge/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/nouoxu/forge)](https://github.com/nouoxu/forge/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-orange.svg)](LICENSE)
[![Website](https://img.shields.io/badge/website-forge.xulang.org-FB923C)](https://forge.xulang.org/zh/)

[English](README.md) | 简体中文 | [官方网站](https://forge.xulang.org/zh/) | [下载发行版](https://github.com/nouoxu/forge/releases/latest)

**Forge**（`org.xulang.forge`，中文名 **天工**）是一款轻快好用的跨平台代码与文本编辑器，适合日常写代码、记笔记、查看大日志文件 —— 启动迅速、内存占用低，打开十万行大文件依然流畅跟手，隶属 [Xu 生态系统](https://xulang.org/zh/ecosystem/)。

> 学术论文、协议与技术标准致谢：见 [REFERENCES.md](REFERENCES.md)。

## 主要用途与优点

- **秒开轻快，大文件不卡顿**：无论日常脚本、笔记还是十万行日志，打开即用、滚动顺滑、占用内存少。
- **30 种语言开箱高亮**：支持常见编程语言、配置文件及 Markdown 内嵌代码块高亮，内置括号匹配、自动缩进、注释切换，中英文混排对齐准确。
- **趁手的日常编辑体验**：多光标编辑、撤销/重做、快速打开文件（`Cmd+P`）、模糊命令面板（`Cmd+Shift+P`）、查找与全部替换、项目全局搜索，并原生兼容 UTF-8 与 GBK 编码。
- **清爽高效的多标签工作台**：支持左右分屏、可折叠输出/问题面板（点击错误直达行号）、代码缩略图，并可直接运行 Xu 检查/格式化/构建。
- **外观高度自由定制**：内置 10 套精选主题与 3 套示例皮肤，配套可视化 **皮肤工坊**，支持自定义配色、壁纸、圆角与字体，保存即生效。
- **全平台原生体验与安全更新**：覆盖 macOS、Windows、Linux 与 XUOS，内置中/英/日三语界面，支持一键检查更新与失败回滚。

## 皮肤自定义（`.skin.xun`）

Forge 内置 10 套主题皮肤，并在 [`skins/`](skins/) 目录附带 3 套自定义示例皮肤（`sakura-glass.skin.xun`、`cyber-amber.skin.xun`、`aurora-grid.skin.xun`）。点击标题栏右侧的当前皮肤胶囊或调色板图标即可打开 **皮肤工坊（Skin Studio）**（默认侧边停靠并排实时预览，可点击图钉切换浮层）：

- **预设（Presets）**：2×4 微缩 IDE 预览卡片浏览内置与自定义皮肤，支持 **锁定形态（Lock Style）** 混搭配色与几何质感，并支持自定义命名保存、克隆、删除及打开 `.skin.xun` 源码 `Cmd+S` 热重载
- **调色（Palette）**：全部 **24 个语义色槽**（界面 / 编辑 / 语法各 8 个）自由编辑，支持 **HSL（360° 彩虹色相条）/ RGB** 双模式切换、`#RRGGBB` 输入、**32 步撤销/重做**、**一键配色（Harmonize）** 与 **深浅反转（Invert）**
- **材质（Surface）**：支持 5 种背景质感（`Solid` / `Gradient` / `Dots` / `Grid` / 自定义 **PNG 壁纸**）、连续可调的 **背景强度（0–100%）** 与 **圆角半径（0–14px）** 滑条、行号栏风格（`Normal` / `Minimal` / `Accent`）、滚动条形态（`Pill` / `Thin` / `Classic` / `Hidden`）、侧边栏 **左/右切换**、工坊 **停靠/浮层** 以及 `[typography]` 自定义 `.ttf` 字体

命令行选项：

```bash
./build/forge --list-skins
./build/forge --skin skins/aurora-grid.skin.xun --sidebar-side right --chrome compact main.xu
./build/forge --generate-skin "#8B5CF6" --bg-style dots --bg-strength 55 main.xu
./build/forge --skin-studio --skin-tab palette main.xu
./build/forge --skin tokyo-night --export-skin my-skin.skin.xun
./build/forge self-update --check          # 检查 GitHub Releases 更新（支持 --url <mirror>）
./build/forge self-update                  # 下载并经 SHA-256 校验后原子自更新
./build/forge self-update --rollback       # 回滚上一版本二进制 / .app 备份
./build/forge --updates                    # 启动并直接打开「版本更新」页签
```

## 桌面应用安装与启动

将 **Forge（天工）** 作为原生桌面应用安装，可直接从 **启动台 / 聚焦搜索 / `/Applications` / 访达右键「打开方式」**（macOS）、**双击无黑框 `forge.exe`**（Windows `WINDOWS_GUI`）或 **系统应用菜单**（Linux）启动：

- **macOS（推荐）**：
  ```bash
  brew install --cask nouoxu/tap/forge
  ```
  或前往 [GitHub Releases](https://github.com/nouoxu/forge/releases/latest) 下载 `Forge-*-macos-*.dmg` / `Forge-*-macos-*.pkg`（或 `forge-*-macos-*-app.tar.gz`）。源码本地直装：`make install-app`（安装带 `Forge.icns` 图标与文件关联的 `/Applications/Forge.app`）。
- **Windows（`x64` / `arm64`）**：下载原生安装向导 `Forge-*-windows-*-setup.exe`（基于 `xu setup` / `XUPACK02`，支持开始菜单快捷方式、加入 `PATH` 与系统卸载入口），或下载便携版 `forge-*-windows-*.zip`（无黑框 `WINDOWS_GUI` 子系统 `forge.exe`，附带 `install-windows.ps1` / `uninstall-windows.ps1`）。
- **Linux（`x64` / `arm64` / `riscv64` / `loongarch64`）**：下载 `forge-*-linux-*.tar.gz` 解压后执行 `./install-desktop.sh` 注册 `forge.svg` 图标与 `forge.desktop`。
- **XUOS（`x64` / `arm64`）**：下载 `forge-*-xuos-*.tar.gz`（`.xex` + `manifest.xun`）。

完整产物与校验说明请访问 [forge.xulang.org/zh/install/](https://forge.xulang.org/zh/install/)。

## 构建与验证

```bash
make build              # 构建宿主程序 build/forge
make install-app        # 构建并安装 /Applications/Forge.app（macOS）
make test               # 运行编辑引擎、工作台与大文件性能回归测试
make bench              # 构建并运行原生大文件效率基准测试
make smoke              # 运行无头自检与 CLI --check / --fmt 检查
make screenshot         # 导出 build/screenshot.png
make check              # 执行全部 10 目标跨平台类型检查
make verify-standalone  # 在 /tmp 隔离目录验证零耦合 10 目标检查
make xuos-x64 xuos-arm64
python3 scripts/check_layering.py
python3 scripts/check_version.py
```

## 参与贡献与开源许可

欢迎提交 Issue 与 Pull Request，详见 [CONTRIBUTING.md](CONTRIBUTING.md)。

代码采用 MIT 许可证发布（见 [LICENSE](LICENSE)）。`assets/` 内置字体遵循 SIL OFL 1.1 / Apache 2.0 协议（详见 [assets/FONT_LICENSE.txt](assets/FONT_LICENSE.txt)）。
