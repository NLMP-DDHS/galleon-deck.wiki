# Galleon Deck

**Galleon Deck** is the desktop app for [galleon-deck](https://github.com/NLMP-DDHS/galleon-deck), which drives the Stream Deck part of the **Corsair Galleon 100 SD** keyboard on Linux: the 12 LCD keys, the top screen and the two dials. Use it to design what the deck shows and what each key does. A live preview shows the result, and the real deck updates within a second of each change.

![The Galleon Deck app](https://raw.githubusercontent.com/NLMP-DDHS/galleon-deck/main/docs/screenshot.png)

> Not affiliated with Corsair or Elgato.

---

## Contents

- [How the pieces fit](#how-the-pieces-fit)
- [Install](#install)
- [Opening the app](#opening-the-app)
- [Profiles and pages](#profiles-and-pages)
- [Editing a key](#editing-a-key)
- [Look: themes and colours](#look-themes-and-colours)
- [Settings](#settings)
- [Using the deck](#using-the-deck)
- [Config files](#config-files)
- [Command line](#command-line)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)

---

## How the pieces fit

| Piece | Command | What it does |
|---|---|---|
| **Service** | `galleon-deck` | Runs in the background as a systemd user service. It talks to the keyboard, draws the keys and screen, and carries out key actions. |
| **App** | `galleon-deck-config` | The GTK 4 / libadwaita editor described on this page. It only edits the config files. The service picks up each change. |
| **Config** | `~/.config/galleon-deck/` | Commented TOML files. The app writes them, and you can also edit them by hand. |

The app and the service never talk to each other directly: **the files are the interface**. That means:

- you can close the app at any time. The deck keeps running.
- a hand edit to a file shows up in the app the next time you open it.
- if the service stops, the keyboard falls back to its built-in numpad mode.

---

## Install

```sh
git clone https://github.com/NLMP-DDHS/galleon-deck
cd galleon-deck
./install.sh
```

The installer adds the packages for your distro (pacman, apt, dnf or zypper), installs the service and app into `~/.local`, creates a starter config, asks for `sudo` once to install a udev rule, and starts the service.

| Option | Effect |
|---|---|
| `--dev` | Run from the git checkout instead of copying files |
| `--no-deps` | Skip installing packages |
| `--no-root` | Print the root commands instead of running them |

To remove it: `./uninstall.sh`. Add `--purge` to also delete your config.

**Requirements:** Python 3.10+ (3.10 needs `tomli`). The app needs GTK 4 and libadwaita 1.5 or newer. The service needs neither.

---

## Opening the app

Launch **Galleon Deck** from your app menu, or run:

```sh
galleon-deck-config
```

The window has a **profile** and **page** selector at the top, a **live preview** of the deck, and editing panels:

| Panel | Use it for |
|---|---|
| **Key** | The key you clicked in the preview: its label, icon, image, colours and action |
| **Look** | The profile's theme, a theme built from your wallpaper, and single-colour tweaks |
| **Settings** | Settings for the whole deck: brightness, volume step, clock, start profile, boot animation, auto-switching, wallpaper detection |

Every change is **saved immediately**. The app has no Save button.

If a config file has an error, a banner in the app and a message on the deck's screen tell you where. The service keeps running.

---

## Profiles and pages

A **profile** is a full set of pages with its own theme, such as `desktop` or `gaming`. A **page** is one screen of 12 keys.

- Use the menus next to the profile and page selectors to **add, rename, reorder or delete** them.
- **Start page** (Look panel → Pages) is the page a profile opens on. Pressing the right dial returns to it.
- **Settings page**: each profile gets a generated last page with a key per theme, a wallpaper-theme key, brightness −/+, and a key per profile. You can turn it off per profile.

### Auto-switching

The deck can change profile when a game or app gets focus. In **Settings → Auto-switch profiles**, add rules that map a window class (a regular expression) to a profile. You can also choose the profile for **other windows** that no rule matches.

```toml
[auto_switch]
fallback = "desktop"
rules = [
  { class = "^(steam_app_.*|gamescope)$", profile = "gaming" },
]
```

A profile you pick by hand stays until you focus a window that a rule sends to another profile.

Auto-switching works on **Hyprland, Sway, i3, niri and any X11 session**. It doesn't work on GNOME or KDE Plasma under Wayland, because they don't expose the focused window.

To find a window's class, run `hyprctl activewindow`, `swaymsg -t get_tree`, or `xprop WM_CLASS`.

---

## Editing a key

Click a key in the preview to select it, and **drag keys** to rearrange them. Keys are numbered left to right, top to bottom, 3 across and 4 down. The top-left key is 1.

### Look

| Field | Notes |
|---|---|
| **Label** | Text under the icon |
| **Icon** | A searchable picker with 10,000+ Nerd Font icons |
| **Image** | A PNG or JPEG instead of an icon |
| **Colours** | Text, background and border. Each is the theme default, a theme colour (`fg`, `accent`, `frame`, `dim`, `border`, `key_bg`, `bg`) or a custom colour. |

Theme colours follow the profile's theme when you change it. Custom colours stay fixed.

### When pressed

| Action | Example | Behaviour |
|---|---|---|
| **Nothing** | – | A label or decoration only |
| **Press a key** | `KP7`, `F5`, `ENTER` | Holds the key down while you hold the deck key |
| **Shortcut** | `SUPER+SHIFT+S` | Sends the combination |
| **Run a command** | `firefox` | Runs through the shell. Turn on **Flash ✓ / ✗** to show on the key whether the command succeeded. |
| **Media control** | play-pause, next, previous, stop | Controls the current player via MPRIS |
| **Go to page** | `apps`, or `back` | Switches page within the profile |
| **Switch profile** | `gaming` | Switches to another profile |

Key names are Linux input names without the `KEY_` prefix: `A`, `F5`, `ENTER`, `KP0`–`KP9`, `KPDOT`, `KPENTER`, `KPPLUS`, `KPMINUS`, `KPASTERISK`, `KPSLASH`, `VOLUMEUP`, and so on.

---

## Look: themes and colours

**Built-in themes:** `amber` (default), `cyberpunk`, `synthwave`, `matrix`, `arctic`, `hud`, `mono`, plus `wallpaper`.

- **Theme** sets the look for the whole profile. Each profile can use a different theme.
- **Theme from wallpaper → Generate now** builds a palette from your current wallpaper. Turn on **Follow wallpaper changes** to rebuild it within about 10 seconds of a wallpaper change.
- **Colour tweaks** change single colours for this profile only, without editing the theme:

| Colour | Used for |
|---|---|
| Screen background (`bg`) | Top screen background |
| Key background (`key_bg`) | Key faces |
| Text and icons (`fg`) | Labels and icons |
| Highlight (`accent`) | Highlights, the active page, the clock |
| Screen frame (`frame`) | The top screen's border |
| Secondary text (`dim`) | Less important text |
| Key borders (`border`) | The outline around each key |

The app finds your wallpaper through **noctalia, swww, hyprpaper or GNOME**. For anything else, set a command that prints the wallpaper's path in **Settings → Wallpaper theme**, for example `swww query`.

---

## Settings

| Group | Setting | Default |
|---|---|---|
| **Deck** | Brightness | 70 % (10–100) |
| | Volume step per dial click | 2 % (1–10) |
| | Clock format (strftime) | `%H:%M` (e.g. `%I:%M %p`) |
| | Start profile | `desktop` |
| **Boot animation** | Enabled | on |
| | Speed | 1.0× (0.25–2.0) |
| | Title | `GALLEON DECK` |
| | Status lines (`LABEL\|STATUS`, up to 6) | Deck link, profiles, keys, dials |
| | Logo | A transparent PNG. Without one, the title is the logo. |
| | Custom animation | Your own GIF, APNG or WebP instead |
| **Auto-switch** | Rules and fallback profile | See [Auto-switching](#auto-switching) |
| **Wallpaper theme** | Wallpaper command, fonts | Auto-detect; Quantico |

The boot animation plays at login and whenever the keyboard is plugged in. Any key or dial skips it.

---

## Using the deck

**Top screen:** current profile and page, clock and date, what's playing, and a volume bar.

**Dials:**

| Dial | Turn | Press | Hold + turn |
|---|---|---|---|
| **Left** | Volume up/down | Mute | – |
| **Right** | Next/previous page | Back to start page | Switch profile |

Volume uses PipeWire (`wpctl`) or PulseAudio (`pactl`). The "now playing" line needs `playerctl`.

---

## Config files

```
~/.config/galleon-deck/
├── config.toml           global settings, auto-switch, boot animation, wallpaper theme
├── profiles/<name>.toml  one per profile: its theme and pages of keys
└── themes/<name>.toml    your own themes, or overrides of built-in ones
```

A profile file:

```toml
theme = "hud"
start_page = "game"

[[page]]
name = "game"
keys = [
  { icon = "\U000F036D", label = "Mic", exec = "wpctl set-mute @DEFAULT_AUDIO_SOURCE@ toggle" },
  { icon = "\U000F066F", label = "Discord", exec = "discord" },
  { icon = "\U000F0100", label = "Shot", confirm = true, exec = "grim ~/shot.png" },
  { label = "7", key = "KP7" },
  { icon = "\U000F040E", label = "Play", media = "play-pause" },
  {},                                     # blank key
  { icon = "\U000F02DC", label = "desktop", profile = "desktop", fg = "accent" },
]
```

A theme file only needs the values it changes. For example, `themes/amber.toml` with `accent = "#ffd700"` changes one colour of the built-in theme.

[`examples/config.toml`](https://github.com/NLMP-DDHS/galleon-deck/blob/main/examples/config.toml) documents every option.

---

## Command line

| Command | Purpose |
|---|---|
| `galleon-deck-config` | Open the app |
| `galleon-deck --theme-from-wallpaper [image]` | Build the wallpaper theme from a terminal |
| `systemctl --user restart galleon-deck` | Restart the service and replay the boot animation |
| `systemctl --user status galleon-deck` | Check whether the service is running |
| `journalctl --user -u galleon-deck -f` | Follow the service log |

---

## Troubleshooting

**The deck shows its own screen and acts as a numpad.**
The service isn't running or can't reach the device. Check `journalctl --user -u galleon-deck`. If the log says *permission denied*, the udev rule isn't active: re-run `./install.sh` or replug the keyboard.

**Changes in the app don't appear on the deck.**
Check that the service is running (`systemctl --user status galleon-deck`). A config error appears on the deck's screen and in the app's banner.

**Numpad keys type arrows or Home/End.**
NumLock is off. The service turns it on for its virtual keyboard on Hyprland and X11. On other desktops, turn NumLock on.

**A key that launches an app does nothing.**
The command isn't on the service's `PATH`. The systemd unit adds `~/.local/bin`. Use full paths for anything else, and test the command in a terminal first.

**Auto-switch doesn't react.**
Check your desktop is supported (see [Auto-switching](#auto-switching)), then check the class regex against the window's real class.

**The app won't start.**
It needs GTK 4 and libadwaita 1.5 or newer. Run `galleon-deck-config` from a terminal to see the error.

---

## FAQ

**Does it replace Elgato's Stream Deck software?**
For this keyboard, yes. Elgato's software only runs on Windows and macOS.

**What happens if I uninstall or stop the service?**
The keyboard returns to its standalone mode: the keys act as a numpad and the dials control volume.

**Is the RGB backlight supported?**
Not yet. Colour writes with the wrong layout froze typing until the keyboard was unplugged, so this is on hold.

**How does it talk to the hardware?**
The service sends a keep-alive every 500 ms to keep the deck in host mode, draws JPEG images to the keys and screen, reads key and dial reports, and types through a uinput virtual keyboard. See [docs/PROTOCOL.md](https://github.com/NLMP-DDHS/galleon-deck/blob/main/docs/PROTOCOL.md). The protocol comes from [node-elgato-stream-deck](https://github.com/Julusian/node-elgato-stream-deck), v7.5.0 and later.

**Which distros and desktops work?**
It's developed on CachyOS with Hyprland. It supports Arch-based, Debian 13+/Ubuntu 24.04+, Fedora and openSUSE, on any Wayland or X11 desktop. Reports and pull requests are welcome.

---

*License: MIT*
