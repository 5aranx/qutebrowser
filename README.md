<div align="center">

# 🧭 qutebrowser Configuration
### Keyboard-Driven, Vim-Style Browsing — config.py with Custom Bindings, Search Keywords and a Dark Palette

[![qutebrowser](https://img.shields.io/badge/Browser-qutebrowser-58A6FF?style=flat)](https://qutebrowser.org/)
[![Python](https://img.shields.io/badge/Config-Python_3-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![Vim](https://img.shields.io/badge/Navigation-Modal_%7C_Vim_Keybinds-019833?style=flat&logo=vim&logoColor=white)](https://www.vim.org/)
[![DuckDuckGo](https://img.shields.io/badge/Search-DuckDuckGo-DE5833?style=flat&logo=duckduckgo&logoColor=white)](https://duckduckgo.com/)
[![mpv](https://img.shields.io/badge/Media-mpv-691F69?style=flat&logo=mpv&logoColor=white)](https://mpv.io/)

<br/>

<p align="center">
  <b>A keyboard-first qutebrowser setup: hint bindings for mpv and downloads, ten search keywords and a dark interface palette.</b><br/>
  Everything lives in one <code>config.py</code> — per-site user agents and notification permissions, quickmarks, status/tab bar toggles and one-key cycling of site-wide stylesheets from solarized-everything-css.
</p>

</div>

---

## 📌 Executive Summary

A qutebrowser configuration for keyboard-driven, Vim-style browsing. `config.py` started as qutebrowser's own `:config-write-py` output and was then edited by hand. It calls `config.load_autoconfig(False)`, so settings saved with `:set` into `autoconfig.yml` are ignored and `config.py` is the single source of truth. qutebrowser's default modal bindings stay intact; the config adds media hints, bar toggles, stylesheet cycling, command aliases, search-engine keywords, per-site overrides and a dark colour scheme.

---

## ✨ Features

- **Vim-style modal browsing** — the built-in bindings (`j`/`k`/`h`/`l` scrolling, `f` hints, `d` to close a tab, `o` to open a URL) plus the custom bindings and aliases below.
- **Dark interface** — custom colours for completion, the status bar in normal, insert, passthrough and command mode, tabs (including pinned tabs), hints, downloads and messages; Source Code Pro at 11 pt; tab bar always shown.
- **Media and theming hints** — play a hinted link in mpv, download it with youtube-dl, or toggle one of five solarized-everything-css site stylesheets.
- **Per-site behaviour** — custom user agents for WhatsApp Web, Google Accounts/Docs/Drive and Slack; notifications allowed for Reddit and YouTube.
- **Defaults** — `start.duckduckgo.com` as start and default page, downloads to `~/Downloads`. Page dark mode (`colors.webpage.darkmode.enabled`) and dmenu-based `o` / `O` bindings are present but commented out.

---

## ⌨️ Usage

### Custom bindings (`config.py`)

| Keys | Action |
|---|---|
| `M` | Hint a link and play it in mpv (replaces the default bookmark-add binding) |
| `Z` | Hint a link and download it with `youtube-dl` in an st terminal |
| `t` | Open a URL in a new tab (`:open -t`) |
| `xb` · `xt` · `xx` | Toggle the status bar · the tab bar · both |
| `,ap` · `,dr` · `,gr` | Toggle the apprentice · darculized · gruvbox site stylesheet |
| `,sd` · `,sl` | Toggle the solarized-dark · solarized-light site stylesheet |
| `:q` · `:w` · `:wq` | `quit` · `session-save` · `quit --save` |

### Search keywords

Prefix a search with a keyword, e.g. `o` then `aw systemd`; text without a keyword that is not a URL goes to DuckDuckGo.

| Keyword | Target |
|---|---|
| *(default)* | DuckDuckGo |
| `am` · `aw` · `gg` | Amazon · ArchWiki · Google search |
| `ai` · `strm` · `ub` | Perplexity · enorme.tv · Urban Dictionary search |
| `yt` | YouTube search |
| `re` · `wiki` | Reddit `r/<term>` · Wikipedia article `<term>` |

Quickmarks: `yt`, `nm` and `im` (load with `b`).

### Built-in essentials

| Keys | Mode | Action |
|---|---|---|
| `o` / `O` | Normal | Open a URL in the current / a new tab |
| `f` / `F` | Normal | Follow a hinted link in the current / a new background tab |
| `b` | Normal | Load a quickmark |
| `d` / `u` | Normal | Close the tab / undo the last close |
| `gi` | Normal | Focus the first input field on the page |
| `:set <option> <value>` | Command | Change a setting at runtime without restarting |

---

## 🗂️ Repository Structure

```
qutebrowser/                 # repository root
├── README.md
└── qutebrowser/             # the config directory — link or copy it to ~/.config/qutebrowser
    ├── config.py            # the configuration (:config-write-py output, edited)
    ├── autoconfig.yml       # settings saved by :set — ignored, since config.py calls load_autoconfig(False)
    ├── quickmarks           # yt, nm, im
    └── bookmarks/
        └── urls             # bookmark store (empty)
```

---

## 🚀 Quick Start Guide

### 1. Install qutebrowser and the helpers

```bash
sudo pacman -S --needed qutebrowser mpv adobe-source-code-pro-fonts
```

mpv backs the `M` binding and Source Code Pro is the interface font. `Z` additionally needs `st` and `youtube-dl`, which are not in the official Arch repositories (st can be built from [5aranx/suckless](https://github.com/5aranx/suckless)).

### 2. Deploy the configuration

```bash
# Back up an existing qutebrowser configuration
mv ~/.config/qutebrowser ~/.config/qutebrowser.bak 2>/dev/null || true

# Clone the repository and link its qutebrowser/ folder into the XDG config path
git clone https://github.com/5aranx/qutebrowser.git ~/qutebrowser-config
ln -s ~/qutebrowser-config/qutebrowser ~/.config/qutebrowser
```

The configuration sits in the repository's `qutebrowser/` subfolder, so cloning straight into `~/.config/qutebrowser` would leave `config.py` one level too deep.

### 3. Optional — site stylesheets for `,ap` … `,sl`

```bash
git clone https://github.com/alphapapa/solarized-everything-css.git ~/.config/qutebrowser/solarized-everything-css
```

### 4. Launch

```bash
qutebrowser &
```

---

<div align="center">
  <sub>Hints, quickmarks and search keywords — browsing without leaving the home row.</sub><br/>
  <b>Made by Saransh Singh</b>
</div>
