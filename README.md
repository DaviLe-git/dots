# dots

Personal Arch Linux configuration — Hyprland scripted in Lua, plus a **custom Quickshell status bar written in QML with a security focus**: VPN monitoring, tmux integration and quick network actions right on the bar. Tokyo Night palette, Iosevka Nerd Font, one theme for the entire desktop.

![OS](https://img.shields.io/badge/OS-Arch%20Linux-1793D1?style=flat-square)
![WM](https://img.shields.io/badge/WM-Hyprland-00BAF0?style=flat-square)
![Bar](https://img.shields.io/badge/Bar-Quickshell-7aa2f7?style=flat-square)

```sh
git clone https://github.com/DaviLe-git/dots.git ~/dots
cd ~/dots && stow --target="$HOME/.config" hypr
```

## Highlights

- **Security-focused bar.** The network widget detects `tun`/`tap`/`wg`/`ppp` interfaces in addition to the VPN connection type via `nmcli` — clicking the VPN pill **copies the tunnel interface IP to the clipboard** (via `wl-copy`) with a confirmation notification. Off-VPN, the click toggles Wi-Fi radio.
- **Tmux integration.** The tmux pill appears automatically whenever at least one session exists (`tmux list-sessions | wc -l`, refreshed every 10s) and opens `kitty -e tmux attach -t 0` on click.
- **Hyprland in Lua.** Modular config with real comments, loops and variables — no thousand-line config file.
- **A bar written in QML.** Three sections of independent widgets: every widget is a single-purpose `.qml` file you can rearrange or delete freely.
- **One theme file.** `quickshell/Theme.qml` holds the palette, font and spacing metrics — change one value and the whole bar follows.
- **Notifications as a separate process.** The daemon (`Notifications.qml`) runs as its own process via `qs -p`, so the bar can crash without taking notifications down (and vice-versa).
- **Laptop-ready.** Brightness, volume, battery (critical alerts at 20%/10%), bluetooth and media — most keys work even while the screen is locked.

## Screenshots

> Previews rendered from the project's actual `Theme.qml` values.

| Overview with VPN active | Normal Wi-Fi |
| --- | --- |
| ![overview](readme-assets/bar-overview-vpn.png) | ![wifi](readme-assets/bar-wifi.png) |

| VPN IP copied | Calendar + to-dos |
| --- | --- |
| ![vpn](readme-assets/vpn-ip-copied.png) | ![calendar](readme-assets/calendar-todos.png) |

## Video

<!-- Record a screencast (wf-recorder) of the bar in action: workspace switching,
     connecting the VPN, clicking to copy the IP, hovering the volume pill
     and the tmux pill appearing. Drop the file here as demo.mp4. -->

## The bar

Three sections composed of independent widgets:

| Section | Widgets |
| --- | --- |
| **Left** | `Media` — current track via MPRIS |
| **Center** | `Clock`, `Workspaces`, `StartupTodos` |
| **Right** | `Tmux`, `Cpu`, `Volume`, `Battery`, `Bluetooth`, `Network`, `Config` |

### Network widget (VPN) — the heart of the bar

```qml
property bool isVpnActive:
    _rawTypes.indexOf("vpn") !== -1 ||
    _rawTypes.indexOf("tun") !== -1 ||
    _rawTypes.indexOf("wireguard") !== -1 ||
    _rawVpnIp !== ""
```

- Polled via `nmcli` and `ip -4 -o addr show` every 5s
- **Click with VPN active** → copies the tunnel IP (`wl-copy`) + notification
- **Click without VPN** → toggles the Wi-Fi radio
- Icon and color follow the state: VPN (white), Wi-Fi (white), ethernet (blue), offline (muted)

### Tmux widget

- Counts sessions every 10s; the pill only shows when `sessionCount > 0`
- One click opens `kitty -e tmux attach -t 0`

### Interactive widgets

- **Volume**: hover expands into an inline slider (`wpctl`); scrolling on the compact pill adjusts volume
- **CPU**: click opens `htop`; polled every 3s via `top`
- **Battery**: critical notifications at 20%/10% via `notify-send -u critical`
- **Bluetooth**: click toggles power (`bluetoothctl`)
- **Config**: hover reveals lock (`hyprlock`) and poweroff buttons
- **Clock**: click opens a calendar popup with a built-in todo store (`TodoStore`)

## Keybindings

`SUPER` is the Windows key. Full list lives in `hypr/modules/binds.lua`.

### Apps & session

| Key | Action |
| --- | --- |
| `SUPER + Return` | Open terminal (kitty) |
| `SUPER + Q` | Close active window |
| `SUPER + M` | Exit Hyprland |
| `SUPER + L` | Lock screen (hyprlock) |
| `SUPER + E` | File manager (dolphin) |
| `SUPER + D` | App launcher (wofi) |
| `SUPER + W` | Wallpaper picker |
| `SUPER + F2` / `F3` | Brightness −10% / +10% |

### Windows & workspaces

| Key | Action |
| --- | --- |
| `SUPER + arrows` | Move focus |
| `SUPER + CTRL + arrows` | Move window |
| `SUPER + SHIFT + arrows` | Resize window (repeats while held) |
| `SUPER + V` / `P` / `J` | Toggle floating / pseudo-tile / split |
| `SUPER + 1…0` | Switch to workspace |
| `SUPER + CTRL + 1…0` | Move window to workspace |
| `SUPER + S` | Toggle scratchpad workspace (`magic`) |
| `SUPER + scroll` | Cycle through workspaces |

### Media & laptop keys

Work while the screen is locked.

| Key | Action |
| --- | --- |
| `XF86AudioRaise/LowerVolume` | Volume ±5% |
| `XF86AudioMute` / `XF86AudioMicMute` | Mute output / input |
| `XF86MonBrightnessUp/Down` | Brightness ±5% |
| `XF86AudioPlay/Pause/Next/Prev` | Media control (playerctl) |
| `SUPER + SHIFT + S` | Screenshot (flameshot) |

## Dependencies

```sh
sudo pacman -S hyprland kitty wofi dolphin zsh
sudo pacman -S quickshell hyprlock hyprpaper
sudo pacman -S brightnessctl wireplumber playerctl flameshot network-manager-applet
sudo pacman -S tmux networkmanager wl-clipboard   # tmux + VPN widgets
sudo pacman -S ttf-iosevka-nerd
```

## Installation

```sh
git clone https://github.com/DaviLe-git/dots.git ~/dots
cd ~/dots
stow --target="$HOME/.config" hypr     # or: ln -s ~/dots/hypr ~/.config/hypr
```

Log out and back in (or restart Hyprland). The bar expects `qs` (Quickshell) in your `PATH` — autostart launches both the bar and the notification daemon from `modules/autostart.lua`.

## Structure

```
dots/
├── hypr/
│   ├── hyprland.lua          # entrypoint
│   ├── hyprlock.conf         # lock screen
│   ├── modules/              # Hyprland in Lua, one topic per file
│   └── quickshell/           # QML bar + notification daemon
│       ├── shell.qml         # top bar, one instance per monitor
│       ├── Notifications.qml # standalone daemon
│       ├── Theme.qml         # palette, font and metrics (singleton)
│       ├── sections/         # LeftSection / CenterSection / RightSection
│       ├── widgets/          # Network, Tmux, Volume, Battery, …
│       └── components/       # Pill, ClickablePill, CalendarPopup, …
└── README.md
```

## Notes

- GTK/Qt theming is delegated to `qt6ct` via `env.lua`.
- To retheme everything, edit only `Theme.qml`.

## License

These are dotfiles — do whatever you want with them. Attribution appreciated, not required.
