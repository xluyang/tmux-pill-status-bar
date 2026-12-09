<div align="center">

# tmux-pill-status-bar

**胶囊 / 药丸风格的 tmux 状态栏 — Catppuccin Mocha 配色，Nerd Font 圆角分段**

![tmux](https://img.shields.io/badge/tmux-3.2+-1BB91B?style=flat-square&logo=tmux&logoColor=white)
![Lua](https://img.shields.io/badge/Lua-2C2D72?style=flat-square&logo=lua&logoColor=white)
![Nerd Font](https://img.shields.io/badge/Nerd_Font-required-orange?style=flat-square)
![Catppuccin](https://img.shields.io/badge/Catppuccin-Mocha-f5e0dc?style=flat-square)
![License](https://img.shields.io/github/license/xluyang/tmux-pill-status-bar?style=flat-square)
![Last commit](https://img.shields.io/github/last-commit/xluyang/tmux-pill-status-bar?style=flat-square)
![Stars](https://img.shields.io/github/stars/xluyang/tmux-pill-status-bar?style=social)

</div>

把默认的扁平 tmux 状态栏变成一排**浮空胶囊**：每个分段（会话、窗口名、路径、内存、CPU、电池、时钟）都用 Nerd Font 圆角帽（rounded half-circle caps）包起来，胶囊之间透明间隔，没有 powerline 斜线、也没有整条实心背景。

![tmux pill status bar](screenshot.jpg)

## 目录

- [Overview](#overview)
- [Features](#-features)
- [Quick Start](#quick-start)
- [Installation](#installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [FAQ](#faq)
- [Troubleshooting](#troubleshooting)
- [License](#license)
- [Attribution](#attribution)

## Overview

本项目源自 [naivecynics/primary-tmux](https://github.com/naivecynics/primary-tmux)，把它的 `│` 极简分段重设计为**胶囊（pill / capsule）风格**，并把调色板从 Catppuccin **Frappe** 换成 **Mocha**。除 tmux 状态栏外，还附带一个同风格的 Neovim 状态栏（lualine.nvim）配置，让终端顶部和底部视觉一致。

适合谁用：想要一个圆角、留白、低干扰状态栏，又希望它开箱即用、配色与 Catppuccin Mocha 主题统一的 tmux / Neovim 用户。

## ✨ Features

- ⚡ **浮空胶囊分段** — 每个分段是自带圆角帽的独立胶囊，透明间隔、无实心底条
- 🎨 **Catppuccin Mocha 配色** — 蜜桃 / 绿 / 薰衣草 / 蓝，与 Mocha 主题一致
- 🪟 **窗口胶囊** — 活动窗口为蜜桃色实心胶囊，非活动窗口为灰色胶囊，常见工具自动显示 Nerd Font 图标（zsh、fish、nvim、git、ssh、node …）
- ⌨️ **前缀反馈** — 按下 prefix 时会话胶囊变红
- 📊 **系统监控** — 右侧显示内存、CPU、电池（低于 20% 变红）、日期时间
- 🧩 **配套 Neovim 状态栏** — 附带同款胶囊风格的 `lualine.lua`（lazy.nvim 插件 spec）

## Quick Start

```bash
# 1. 克隆到 tmux 配置目录（默认 ~/.config/tmux）
git clone https://github.com/xluyang/tmux-pill-status-bar.git ~/.config/tmux

# 2. 安装 TPM（管理电池 / CPU / 内存插件）
git clone https://github.com/tmux-plugins/tpm.git ~/.tmux/plugins/tpm

# 3. 启动 tmux（或重载：tmux source-file ~/.config/tmux/tmux.conf）
tmux

# 4. 按 prefix（Ctrl-a），再按大写 I 安装插件
```

> 已有 tmux 配置？不要直接覆盖，把 `tmux.conf` 里的状态栏段（`# ==================== 状态栏配置 ====================` 之后的部分）合并进你自己的配置即可。

## Installation

### Requirements

| 依赖 | 版本 / 说明 |
| --- | --- |
| tmux | ≥ 3.2（在 3.5 上测试过） |
| Nerd Font | 必需，用于图标和圆角帽 |
| TPM | 可选，但电池 / CPU / 内存插件依赖它 |
| git | 克隆仓库和安装插件 |

### 安装步骤

```bash
git clone https://github.com/xluyang/tmux-pill-status-bar.git ~/.config/tmux
git clone https://github.com/tmux-plugins/tpm.git ~/.tmux/plugins/tpm
```

启动 tmux，按 `prefix + I`（大写 I）安装插件，然后 `prefix + r` 重载配置。

## Usage

### 状态栏布局

```
[ 会话 ] [ 窗口名 ] [ 路径 ]        [ 1  zsh ] [ 2  nvim ]        [ 内存 ] [ CPU ] [ 电池 ] [ 时间 ]
   蓝        绿         紫            活动=蜜桃   非活动=灰            蓝       绿     绿/红     蜜桃
```

- **左**：会话（prefix 按下时变红）、活动窗口名、当前路径、缩放状态
- **中**：每个窗口一个胶囊，活动窗口蜜桃色实心、非活动窗口灰色实心
- **右**：内存、CPU、电池（<20% 变红）、日期时间

### 键位

prefix 为 `Ctrl-a`：

| 按键 | 作用 |
| --- | --- |
| `-` | 上下分屏 |
| `_` 或 `v` | 左右分屏 |
| `h` `j` `k` `l` | 切换窗格 |
| `H` `J` `K` `L` | 调整窗格大小 |
| `{` `}` | 交换窗格位置 |
| `r` | 重载配置 |
| `z` | 缩放当前窗格（tmux 内置） |

> 这些是个人绑定。如果你只想要状态栏，可删除 `tmux.conf` 中「Prefix / 分屏 / 窗格导航」这几段。

## Configuration

### 配色

胶囊颜色定义在 `colors.conf`（Catppuccin Mocha 调色板），在 `tmux.conf` 里以 `@thm_*` 变量引用。改某个胶囊的颜色，编辑状态栏段里对应的 `#[fg=#{@thm_…}]` / `#[bg=#{@thm_…}]` 即可。例如把会话胶囊从蓝色改成青色：

```tmux
set -ga status-left "#[fg=#{@thm_teal},bg=default]#[fg=#{@thm_base},bg=#{@thm_teal},bold]  #S #[fg=#{@thm_teal},bg=default]"
```

### 刷新频率

CPU / 电池 / 内存默认按 tmux 的 `status-interval`（15 秒）刷新。想要更实时，取消 `tmux.conf` 中这行的注释：

```tmux
set -g status-interval 1
```

## FAQ

<details>
<summary>圆角帽 / 图标显示成方框或乱码？</summary>

终端字体没有 Nerd Font 字形。安装任意 Nerd Font（如 `JetBrainsMono Nerd Font`），并把终端字体设为它。
</details>

<details>
<summary>电池 / CPU / 内存一直不更新？</summary>

默认 15 秒刷新一次。先确认插件已用 `prefix + I` 安装，再把 `set -g status-interval 1` 取消注释。
</details>

<details>
<summary>只想用状态栏，不想要你的键位绑定？</summary>

只保留 `tmux.conf` 里的「插件」「配色」「状态栏配置」三段，删除「Prefix 改为 Ctrl-a」「分屏」「窗格导航」「重载配置」这几段即可。
</details>

<details>
<summary>和 Neovim 状态栏一起用？</summary>

把 `lualine.lua` 放进 `~/.config/nvim/lua/plugins/`（需要 lazy.nvim 和 lualine.nvim），顶部 bufferline 不包含在本仓库范围内。
</details>

## Troubleshooting

| 现象 | 根因 | 处理 |
| --- | --- | --- |
| 状态栏图标乱码 / 方框 | 终端字体不是 Nerd Font | 安装并切换到 Nerd Font |
| 右侧胶囊显示 `#()` 或空 | 插件未安装 | `prefix + I` 安装，再 `prefix + r` |
| 颜色不对 | `colors.conf` 未加载 | 确认它位于 `$XDG_CONFIG_HOME/tmux/colors.conf`（默认 `~/.config/tmux/colors.conf`） |
| 电池颜色恒红 | 电量 <20%，或 `tmux-battery` 未识别到电池 | 检查插件；确认系统电池信息可读 |

## License

[MIT](LICENSE) — 覆盖本仓库的原创改动（胶囊化重写、Mocha 调色板、文档）。

## Attribution

- 基于 [naivecynics/primary-tmux](https://github.com/naivecynics/primary-tmux)（其仓库未附带 LICENSE）。
- 配色来自 [Catppuccin](https://catppuccin.com/) Mocha 调色板。
- 图标来自 [Nerd Fonts](https://www.nerdfonts.com/)。

## ⭐ Star History

[![Star History Chart](https://api.star-history.com/svg?repos=xluyang/tmux-pill-status-bar&type=Date)](https://star-history.com/#xluyang/tmux-pill-status-bar&Date)
