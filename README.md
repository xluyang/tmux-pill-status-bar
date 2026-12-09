# tmux-pill-status-bar

A pill / capsule style status bar for tmux — every segment is wrapped in Nerd Font rounded caps (` … `) and floats on a transparent background, using the Catppuccin **Mocha** palette.

![tmux pill status bar](screenshot.jpg)

> Based on [naivecynics/primary-tmux](https://github.com/naivecynics/primary-tmux), restyled as floating pills.

## Features

- **Floating pill segments** — rounded caps `` / `` with transparent gaps, no powerline slants
- **Left**: session (turns red while the prefix is pending), active window name, current path, zoom state
- **Centre**: one pill per window; the active window is a solid peach pill, inactive windows are muted grey pills; common tools get Nerd Font icons (zsh, fish, nvim, git, ssh, node, …)
- **Right**: memory, CPU, battery (red under 20%), date & time
- Catppuccin **Mocha** palette, Nerd Font icons throughout

## Requirements

- tmux ≥ 3.2
- A [Nerd Font](https://www.nerdfonts.com/) (for the icons and rounded caps)
- [TPM](https://github.com/tmux-plugins/tpm) for the battery / CPU / memory plugins

## Install

Clone into your tmux config directory (defaults to `~/.config/tmux`):

```sh
git clone https://github.com/xluyang/tmux-pill-status-bar.git ~/.config/tmux
```

If you already have a tmux config, merge the files instead of replacing it.

Install the plugins:

```sh
git clone https://github.com/tmux-plugins/tpm.git ~/.tmux/plugins/tpm
```

Then start tmux (or reload with `tmux source-file ~/.config/tmux/tmux.conf`) and press the prefix, then uppercase `I` to install plugins.

## Files

| File | Purpose |
| --- | --- |
| `tmux.conf` | tmux options, plugin declarations, and the pill status bar |
| `colors.conf` | Catppuccin Mocha palette referenced by the status bar |
| `lualine.lua` | Matching pill-style Neovim status line for [lualine.nvim](https://github.com/nvim-lualine/lualine.nvim) |

## Neovim status line

`lualine.lua` is a [lazy.nvim](https://github.com/folke/lazy.nvim) plugin spec that restyles the status line with the same pill aesthetic. Place it in your imported plugin directory (usually `~/.config/nvim/lua/plugins/`).

## Key bindings

The prefix is `Ctrl-a`. After the prefix:

| Keys | Action |
| --- | --- |
| `-` / `v` | Split vertically / horizontally |
| `h` `j` `k` `l` | Move between panes |
| `H` `J` `K` `L` | Resize panes |
| `r` | Reload the config |
| `z` | Zoom the active pane |

These are personal bindings — remove or change them in `tmux.conf` if you only want the status bar.

## Customization

The pill colors live in `colors.conf` (Catppuccin Mocha) and are referenced as `@thm_*` variables in `tmux.conf`. To change a pill's color, edit the corresponding `#[fg=#{@thm_…}]` / `#[bg=#{@thm_…}]` pair in the status bar section of `tmux.conf`.

## License

MIT — this covers the original pill restyling, Mocha palette, and documentation in this repository. The upstream project this is derived from, [naivecynics/primary-tmux](https://github.com/naivecynics/primary-tmux), does not ship a license.
