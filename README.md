# ShyFox CSSHacks

Port of [Naezr/ShyFox](https://github.com/Naezr/ShyFox) on top of [MrOtherGuy/firefox-csshacks](https://github.com/MrOtherGuy/firefox-csshacks) for Firefox 161+.

Original ShyFox is unmaintained and broke in recent Firefox releases due to Nova UI, Popover API, `-moz-pref`, and window control changes. This repo rebuilds the layout using maintained `firefox-csshacks` modules with Firefox 161 compatibility fixes.

## Preview


https://github.com/user-attachments/assets/626ca451-1492-4b2f-b482-6ae22a1bc6be


## Features

- 3 independent panels: Sidebery and a compact bookmarks toolbar on the left, address bar on top, vertical `#TabsToolbar` with a 4xN extensions grid on the right
- auto-hide for any panel with thin border indicators and reveal on hover
- window controls moved to `#TabsToolbar`, collapsing into 3 dots in the top border that expand into a `- □ ×` capsule on hover when both navbar and right toolbar are hidden
- main menu and context menu icons powered by `firefox-csshacks` `iconized_*` modules
- support for Firefox themes, Adaptive Tab Bar Color, private browsing border, and Catppuccin `light-dark()` fallback for the system theme
- Clean Mode to hide the entire UI

## Installation

### 1. Extensions

Install [Sidebery](https://addons.mozilla.org/firefox/addon/sidebery) and [Userchrome Toggle Extended](https://addons.mozilla.org/firefox/addon/userchrome-toggle-extended/).

### 2. Profile files

1. Open `about:support`, find "Profile Directory" and click "Open Directory".
2. Close Firefox.
3. Download this repository (Code -> Download ZIP) or clone it, then copy `chrome/` and `user.js` into your profile directory.

On Linux you can symlink `chrome/` to update via `git pull`:

```bash
git clone https://github.com/mikhailde/shyfox-csshacks.git
mv ~/.mozilla/firefox/<PROFILE>/chrome ~/.mozilla/firefox/<PROFILE>/chrome_backup
ln -sfn "$(pwd)/shyfox-csshacks/chrome" ~/.mozilla/firefox/<PROFILE>/chrome
cp shyfox-csshacks/user.js ~/.mozilla/firefox/<PROFILE>/user.js
```

On fresh Linux installs (Firefox 147+), use `~/.config/mozilla/firefox/<PROFILE>`. If you already have a `user.js`, append instead of overwriting: `(echo; cat shyfox-csshacks/user.js) >> <PROFILE_DIR>/user.js`.

### 3. Sidebery

Open Sidebery with `Ctrl + B` and import `sidebery-settings.json` under Settings -> Help -> Import. Sidebery preserves existing panels on import and places them before `Search` (so you can remove the default `Tabs` panel via right-click -> Remove panel, or customize the imported panels).

### 4. Userchrome Toggle Extended

Open the extension preferences in `about:addons`:

1. Enable `Allow multiple styles to be active together`.
2. Optionally enable `Close popup after clicking toggle`.
3. Set `Status: Enabled` on Style 1 to Style 4, rename them if needed, and set `Default: Toggled` for panels you want hidden on startup.
4. Click `Apply changes`.
5. Assign shortcuts in `about:addons` -> gear icon -> Manage Extension Shortcuts:

| # | Name | Panel | Shortcut |
| --- | --- | --- | --- |
| 1 | Hide Sidebar | Left panel with Sidebery and bookmarks | `Ctrl + Alt + A` |
| 2 | Hide Toolbar | Right vertical toolbar | `Ctrl + Alt + D` |
| 3 | Hide Navbar | Top address bar | `Ctrl + Alt + S` |
| 4 | Clean Mode | Hide all UI without hover reveal | `Ctrl + Alt + C` |

Original ShyFox used `Ctrl + Alt + X` for Clean Mode, which Firefox reserves for the AI chatbot sidebar.

### 5. Toolbar layout

Open Customize Toolbar:

- move extra buttons to the right toolbar `#TabsToolbar` and add a Flexible Space between groups if needed
- keep the Sidebar button on the left side of the navbar so it turns red if Sidebery is closed
- right-click the bookmarks toolbar above Sidebery -> Bookmarks Toolbar -> Always Show if you want it visible on all pages

## Window controls

For systems with right-side window controls:

| Panel state | `- □ ×` placement |
| --- | --- |
| Navbar and Toolbar pinned | Horizontal in the top-right corner |
| Navbar pinned, Toolbar hidden | Horizontal in the top-right corner |
| Navbar hidden, Toolbar pinned | Vertical stack above the right toolbar |
| Navbar and Toolbar hidden | 3 dots in the top border, expanding on hover |
| Clean Mode or Fullscreen `F11` | Hidden |

On macOS and Linux setups with left-side controls, placement mirrors to the top-left corner.

## Customization

- new tab wallpapers live in `chrome/wallpaper.png` and `chrome/wallpaper-light.png`, delete `wallpaper-light.png` to use `wallpaper.png` for all themes
- accent color `#3584E4` is set via `--shy-accent-color` in `chrome/ShyFox/shy-variables.css`, and primary button text color via `--button-text-color-primary` in `userChrome.css` and `userContent.css`
- without custom themes, a Catppuccin `#181825` / `#24273a` dark and `#f0f0f4` / `#ffffff` light fallback is applied, and [Firefox Color](https://addons.mozilla.org/firefox/addon/firefox-color/) or [Adaptive Tab Bar Color](https://addons.mozilla.org/firefox/addon/adaptive-tab-bar-colour/) also work if used one at a time

## `about:config` options

Main flags are already set in `user.js`:

| Flag | `user.js` default | Effect when `true` |
| --- | --- | --- |
| `shyfox.disable.floating.search` | `true` | Disables centered floating urlbar |
| `shyfox.enable.ext.mono.toolbar.icons` | `true` | Monochrome SVG toolbar icons for supported extensions |
| `shyfox.enable.ext.mono.context.icons` | `true` | Monochrome context menu icons for supported extensions |
| `shyfox.enable.context.menu.icons` | `false` | Enables `shy-icons.css` context icons instead of `firefox-csshacks` |
| `shyfox.larger.context.menu` | `false` | Larger context menu item padding |
| `shyfox.disable.compact.unified.extensions` | `false` | Disables the 4xN extensions grid |
| `shyfox.remove.window.controls` | `false` | Hides window controls in all modes |
| `shyfox.force.native.controls` | `false` | Uses native GTK window buttons on Linux instead of Adwaita |
| `shyfox.fill.accent.with.icons.fill.color` | `false` | Uses the current theme icon fill color as accent |

## Structure

```
.
├── assets/                 # Screenshots
├── chrome/
│   ├── chrome/             # Modules from MrOtherGuy/firefox-csshacks
│   ├── ShyFox/             # Adapted ShyFox layout and content/
│   ├── icons/              # Used SVG icons
│   ├── userChrome.css      # Main UI and Firefox 161+ fixes
│   ├── userContent.css     # Sidebery, new tab, and about:*
│   ├── wallpaper.png
│   └── wallpaper-light.png
├── sidebery-settings.json
├── user.js
├── LICENSE
└── README.md
```

## Firefox 161+ changes

- updated CSS syntax to `-moz-pref("...")`, `:not([chromehidden~="toolbar"])`, and boolean XUL attributes `[_moz-menuactive]`, `[collapsed]`, `[disabled]`, `[inFullscreen]`, `[inDOMFullscreen]`, `[open]`
- hid the new vertical launcher `#sidebar-container` / `sidebar-main` and adjusted `.sidebar-browser-stack`
- replaced Nova's 2-sided content border with a uniform 4-sided border on `.browserContainer` and fixed panel hide artifacts via `transition-property`
- fixed urlbar visibility with `#urlbar:popover-open`, including optional Floating Search
- moved window controls into `#TabsToolbar`, added the 3-dot pop-out capsule, and fixed primary button text contrast via `--button-text-color-primary*`
- switched menus to `firefox-csshacks` modules and stripped unused icons and global content styles

## License

[MPL-2.0](LICENSE), based on [Naezr/ShyFox](https://github.com/Naezr/ShyFox) and [MrOtherGuy/firefox-csshacks](https://github.com/MrOtherGuy/firefox-csshacks).
