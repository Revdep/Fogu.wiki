# Terminal

## Tabs and panes
- Tabs with rename, colour and a background: a colour or an image (PNG, JPEG, WebP; cover,
  contain or tile).
- Split panes, resized with the mouse or the keyboard; maximize and equalize.
- Drag and drop tabs, panes and profiles.
- Tab headers shrink to fit before the tab bar scrolls.
- Rounded tiles for panes and panels: Settings → Appearance → Window → *Rounded corners* (on by
  default).

## Rendering
- GPU rendering (wgpu); when the GPU can't start, CPU rendering takes over. Force it with
  `fogu --software-render`.
- Terminal emulation by [`alacritty_terminal`](https://github.com/alacritty/alacritty).

## Selection, copy and paste
- A mouse selection is copied as it ends (`copy_on_select`) and middle click pastes it
  (`paste_on_middle_click`): to PRIMARY on Linux, to the clipboard on macOS.
- Paste asks first for multi-line text (`warn_on_multiline_paste`), trims surrounding whitespace
  (`trim_whitespace_on_paste`) and can turn newlines into spaces (`replace_newlines_on_paste`).
- Bracketed paste is honoured (`bracketed_paste`), and pasted text can't break out of it.
- Programs may write the clipboard through OSC 52 as `osc52_write` allows; profiles can override it.
- Double-click selects a word, up to `word_separators`.

## Find and scroll
- Find in the screen and scrollback: `Ctrl+Shift+F` (macOS `Cmd+F`).
- 10,000 lines of scrollback per pane (`scrollback_lines`).
- A thin scrollbar, shown while scrolled back or under the mouse; drag it, or click its track to
  jump there.
- Typing scrolls back to the bottom (`scroll_on_input`). A wheel notch scrolls 3 lines
  (`wheel_lines`); on a trackpad, one line-height of travel counts as a notch.

## Mouse and links
- Mouse reporting for TUI apps; hold Shift to select anyway.
- Links: OSC 8 hyperlinks plus detected URLs, IP addresses and paths. Hold `Ctrl` (macOS `Cmd`)
  to underline them, and click to open. `http`, `https` and `mailto` open anywhere; files open only
  from a local tab, only if they exist, and never if they are executable; every other scheme is
  blocked.
- Right click (`right_click`): `menu` (default), `paste` or `clipboard`; with the last two,
  Shift+right-click still opens the menu.

## Shell integration
Fogu understands the working directory (OSC 7 and 1337), prompt marks (OSC 133), desktop
notifications (OSC 9 and 777) and progress (OSC 9;4).

## Look
- Colour schemes: Nocturne (default), Fogu Light, Solarized Dark, Dracula, Catppuccin Latte,
  Catppuccin Frappé, Catppuccin Macchiato, Catppuccin Mocha, Gruvbox Dark, Gruvbox Light, Nord,
  Tokyo Night, Tokyo Night Storm, Tokyo Night Moon, Tokyo Night Day, One Dark. In `config.toml`
  use the exact name (`[appearance] color_scheme`).
- Fonts, cursor shape and blink, under `[appearance]`.
- Window opacity (`window_opacity`; switching between opaque and see-through needs a restart) and
  blur (`window_blur`, KDE and macOS only).
- Settings → config.toml: the whole file as text, saved only when it loads.

## Keys

| Action | Linux / Windows | macOS |
|---|---|---|
| New tab / close tab | `Ctrl+Shift+T` / `Ctrl+Shift+W` | `Cmd+T` / `Cmd+W` |
| Rename tab | `Ctrl+Shift+R` | `Cmd+R` |
| Next / previous tab | `Ctrl+Tab` / `Ctrl+Shift+Tab`, `Ctrl+PageDown` / `Ctrl+PageUp` | `Ctrl+Tab` / `Ctrl+Shift+Tab` |
| Go to tab 1-10 | `Alt+1`..`Alt+9`, `Alt+0` | `Cmd+1`..`Cmd+9` |
| Profile picker | `Ctrl+Shift+E` | `Cmd+E` |
| Profiles sidebar / SFTP panel | `Ctrl+Shift+M` / `Ctrl+Shift+O` | `Cmd+Shift+M` / `Cmd+Shift+O` |
| Settings | `Ctrl+,` | `Cmd+,` |
| Split right / split down | `Ctrl+Shift+S` / `Ctrl+Shift+D` | `Cmd+Shift+D` / `Cmd+D` |
| Move between panes | `Ctrl+Alt+Arrows` | `Cmd+Option+Arrows` |
| Resize pane | `Ctrl+Alt+Shift+Arrows` | `Cmd+Option+Shift+Arrows` |
| Maximize pane | `Ctrl+Alt+Enter` | `Cmd+Option+Enter` |
| Close pane | | `Cmd+Shift+W` |
| Copy / paste | `Ctrl+Shift+C` / `Ctrl+Shift+V`, `Shift+Insert` | `Cmd+C` / `Cmd+V` |
| Select all | `Ctrl+Shift+A` | `Cmd+A` |
| Find | `Ctrl+Shift+F` | `Cmd+F` |
| Clear | | `Cmd+K` |
| Scroll a page | `Shift+PageUp` / `Shift+PageDown` | `Option+PageUp` / `Option+PageDown` |
| Top / bottom of scrollback | `Shift+Home` / `Shift+End` | `Shift+PageUp` / `Shift+PageDown` |
| Zoom | `Ctrl+=` / `Ctrl+-` / `Ctrl+0` | `Cmd+=` / `Cmd+-` / `Cmd+0` |
| Full screen | `F11` | `Ctrl+Cmd+F` |

Every action can be rebound under `[hotkeys]`; `pane_resize_step` sets how much a resize moves.

## Command line
```
fogu [--config-dir PATH] [--software-render] [--no-recovery] [--licenses]
```

Keys in backticks live under `[terminal]` in `config.toml` unless noted.
