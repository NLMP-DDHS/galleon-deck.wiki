# Troubleshooting

Most problems fall into one of three places: the **service** can't reach the keyboard, the **config** has an error, or your **desktop** doesn't support a feature. Start with the quick checks, then go to the section that matches what you see.

← Back to [[Home]]

---

## Contents

- [Quick checks](#quick-checks)
- [Reading the log](#reading-the-log)
- [The deck shows its own screen / acts as a numpad](#the-deck-shows-its-own-screen--acts-as-a-numpad)
- [Permission denied](#permission-denied)
- [Changes don't reach the deck](#changes-dont-reach-the-deck)
- [Config errors](#config-errors)
- [Keys](#keys)
- [Icons, fonts and images](#icons-fonts-and-images)
- [Auto-switching](#auto-switching)
- [Top screen and dials](#top-screen-and-dials)
- [Wallpaper theme](#wallpaper-theme)
- [The app](#the-app)
- [Boot animation](#boot-animation)
- [Reinstalling or resetting](#reinstalling-or-resetting)
- [Reporting a bug](#reporting-a-bug)

---

## Quick checks

Run these first. They settle most problems.

```sh
systemctl --user status galleon-deck          # is the service running?
journalctl --user -u galleon-deck -n 50       # what did it last say?
lsusb | grep -i 1b1c:2b18                     # does the system see the deck?
ls -l /dev/hidraw* /dev/uinput                # device nodes present?
```

A healthy log looks like this:

```
config loaded: profiles desktop, gaming
connected: /dev/hidraw7
profile: desktop
```

To restart the service (this also replays the boot animation):

```sh
systemctl --user restart galleon-deck
```

---

## Reading the log

The service logs to the systemd journal. Follow it live while you reproduce a problem:

```sh
journalctl --user -u galleon-deck -f
```

If you don't use systemd, the service starts from XDG autostart instead. Run `galleon-deck` in a terminal to see its output.

| Message | Meaning | See |
|---|---|---|
| `connected: /dev/hidrawN` | The service reached the deck | – |
| `disconnected` | The keyboard was unplugged or reset. The service reconnects on its own. | – |
| `open /dev/hidrawN: [Errno 13] Permission denied` | The udev rule isn't active | [Permission denied](#permission-denied) |
| `device error: …` | USB communication failed mid-session. The service retries every second. | [The deck shows its own screen](#the-deck-shows-its-own-screen--acts-as-a-numpad) |
| `config: …` | A config file has an error. The deck's screen shows it too. | [Config errors](#config-errors) |
| `key N: …` | Key N's action failed, for example an unknown key name | [Keys](#keys) |
| `image …: …` | An image file couldn't be loaded | [Icons, fonts and images](#icons-fonts-and-images) |
| `auto-switch: no window focus source for this desktop…` | Auto-switching isn't available here | [Auto-switching](#auto-switching) |
| `window focus (…): …` | Reading the focused window failed | [Auto-switching](#auto-switching) |
| `wallpaper theme: no wallpaper found` | No wallpaper source was detected | [Wallpaper theme](#wallpaper-theme) |
| `no page named '…'` | A key points at a page that doesn't exist | [Config errors](#config-errors) |
| `theme …: …` | A file in `themes/` has a TOML error | [Config errors](#config-errors) |

---

## The deck shows its own screen / acts as a numpad

The keyboard's firmware returns to **standalone mode** when it stops receiving the service's keep-alive (sent every 500 ms). This means the service isn't running or can't talk to the deck.

1. **Is the service running?** `systemctl --user status galleon-deck`
   - *inactive / not found:* start it with `systemctl --user enable --now galleon-deck`. If the unit doesn't exist, re-run `./install.sh`.
   - *failed:* read the log. The service restarts itself 3 s after a crash, so a repeating failure points at a config or permission problem.
2. **Is the service tied to your session?** The unit is `PartOf=graphical-session.target`. Some desktops never start that target. If the service doesn't start at login, check with `systemctl --user status graphical-session.target`. Without it, start the service through XDG autostart instead: `cp data/applications/galleon-deck-autostart.desktop ~/.config/autostart/` from the repo, then `systemctl --user disable galleon-deck` so it doesn't run twice. The installer does this for you when there's no systemd user session.
3. **Does the system see the deck?** `lsusb | grep 1b1c:2b18`. If nothing shows up, try another USB port or cable. A USB hub or KVM switch can hide the Stream Deck interface.
4. **Permission denied in the log?** See the next section.

---

## Permission denied

The service needs access to two device nodes that udev leaves root-only by default:

| Node | Used for |
|---|---|
| `/dev/hidrawN` (USB `1b1c:2b18`) | Drawing to the keys and screen, reading keys and dials |
| `/dev/uinput` | The virtual keyboard that types numpad keys and shortcuts |

The installer adds `/etc/udev/rules.d/71-galleon-deck.rules`, which grants access to the logged-in user (`uaccess`). If you still get permission errors:

```sh
cat /etc/udev/rules.d/71-galleon-deck.rules   # is the rule installed?
getfacl /dev/uinput                            # your user should appear here
```

Reload the rules and replug the keyboard:

```sh
sudo udevadm control --reload
sudo udevadm trigger
```

Things to know:

- **The rule number matters.** It must sort *before* `73-seat-late.rules`, which applies the `uaccess` ACL. Don't rename it to 80-something.
- **`uaccess` only applies to a local, active session.** Over SSH, or from a session logind doesn't consider active, you get no access. Check with `loginctl show-session $XDG_SESSION_ID -p Active`.
- **`/dev/uinput` may be missing** if the `uinput` module isn't loaded: `sudo modprobe uinput`. To load it at every boot: `echo uinput | sudo tee /etc/modules-load.d/uinput.conf`.
- If `sudo` couldn't run during install, `./install.sh --no-root` prints the exact root commands to run yourself.

---

## Changes don't reach the deck

The app writes files and the service checks them about once a second. If an edit doesn't show up:

- **Is the service running?** Nothing updates while it's stopped. The app still saves your changes.
- **Is there a config error?** The service keeps showing the last good config and puts the error on the deck's screen. See [Config errors](#config-errors).
- **Are you looking at the right profile?** Auto-switching may have moved the deck to another profile. The top screen shows the current profile and page.
- **Did you edit a file somewhere else?** The service only reads `~/.config/galleon-deck/`. A `--dev` install still uses that folder for its config.

---

## Config errors

When a file can't be used, the service **keeps running with the last good config**. It shows the error on the deck's top screen, and the app shows it in a banner. Fix the file, and the error clears on the next save.

| Error | Fix |
|---|---|
| `profiles/X.toml: …` (TOML syntax) | Check quotes, commas and brackets near the reported line. Nerd Font icons need the `"\U000F0XXX"` form (a capital `U`, eight hex digits). |
| `… no [[page]] entries` | Every profile needs at least one `[[page]]` |
| `… a [[page]] has no name` | Add `name = "…"` to each page |
| `page 'X' has N keys; the deck has 12` | A page lists more than 12 keys. Use `{}` for blanks, and at most 12 entries. |
| `unknown theme 'X' (have: …)` | Use one of the listed themes, or create `themes/X.toml` |
| `no profiles in profiles/*.toml` | The `profiles/` folder is empty or missing. Copy one from [`examples/profiles`](https://github.com/NLMP-DDHS/galleon-deck/tree/main/examples/profiles). |
| `auto_switch rule points at unknown profile 'X'` | Create that profile, or fix the rule's `profile =` |
| `no page named 'X'` | A `page = "X"` key points at a page that doesn't exist in this profile. Page names are case-sensitive. |

To check a TOML file by hand:

```sh
python3 -c 'import tomllib,sys; tomllib.load(open(sys.argv[1],"rb"))' ~/.config/galleon-deck/profiles/desktop.toml
```

---

## Keys

### Numpad keys type arrows, Home/End or PgUp/PgDn

NumLock is off. The service turns it on for its own virtual keyboard on **Hyprland** and **X11**. On other desktops, the NumLock state is shared across keyboards: turn NumLock on, or set your desktop to enable it at login.

### A key that runs a command does nothing

- **Test the command in a terminal first.** The service runs it with `sh -c`, and its output goes nowhere.
- **It's not on the service's `PATH`.** The service runs with `~/.local/bin:/usr/local/bin:/usr/bin:/bin`. Anything else (Flatpaks, `~/bin`, a Cargo or npm path) needs a full path: `exec = "/var/lib/flatpak/exports/bin/com.discordapp.Discord"` or `exec = "flatpak run com.discordapp.Discord"`.
- **Turn on `confirm = true`** (in the app: *Flash ✓ / ✗ when it finishes*). The key flashes ✗ if the command exits non-zero.
- **GUI apps that open and close at once** usually lack session variables. Under uwsm, the service launches commands through `uwsm app` so they get the full session environment. Without uwsm, make sure your session imports its environment into systemd: `systemctl --user import-environment WAYLAND_DISPLAY DISPLAY XDG_CURRENT_DESKTOP`, or `dbus-update-activation-environment --systemd --all`.

### A shortcut or key does nothing / the log says `unknown key 'X'`

Key names are Linux input names without `KEY_`: `A`, `F5`, `ENTER`, `KP7`, `KPENTER`, `VOLUMEUP`, and so on. Modifiers accept `CTRL`, `SHIFT`, `ALT`, `SUPER` (also `WIN` or `META`). Join them with `+`: `CTRL+SHIFT+T`. The full list is in `/usr/include/linux/input-event-codes.h`.

### A shortcut reaches the wrong app

Shortcuts go to whatever window has focus, as if you pressed them on the keyboard. Focus the target window first, or use a command (`exec`) that targets the app directly, for example `hyprctl dispatch …`, `playerctl`, or `wpctl`.

---

## Icons, fonts and images

### Icons show as boxes or blanks

The Nerd Font symbols font is missing. Check with `fc-list | grep "Symbols Nerd Font"`. The installer installs it (from a package or a download). Otherwise, install `ttf-nerd-fonts-symbols` (Arch) or any *Symbols Nerd Font*, then restart the service.

### Text uses the wrong font

Themes use Quantico (amber) and JetBrains Mono (several others). The service looks fonts up with `fc-match`, so a missing font silently falls back to a default. Check with `fc-list | grep -i quantico`. The installer downloads Quantico to `~/.local/share/fonts` when the distro doesn't package it.

### Icon search in the app finds nothing

Icon search reads the font's glyph names and needs **fontTools** (`python-fonttools` / `python3-fonttools`). Without it you can still paste an icon's code.

### An image doesn't appear

- Paths are relative to `~/.config/galleon-deck/`, or absolute (`/home/you/Pictures/x.png`). A leading `~` doesn't work here: write the full path.
- Use PNG or JPEG. Keys are small and square, so crop large images first.
- Check the log for `image …:` messages.

---

## Auto-switching

### Nothing happens when I focus a game

1. **Is your desktop supported?** It works on Hyprland, Sway, i3, niri and any X11 session. It **isn't supported yet on GNOME or KDE Plasma under Wayland** ([#3](https://github.com/NLMP-DDHS/galleon-deck/issues/3)). The log says so at startup.
2. **Does the regex match?** Find the real class:

   | Desktop | Command |
   |---|---|
   | Hyprland | `hyprctl activewindow` (the `class:` line) |
   | Sway / i3 | `swaymsg -t get_tree` / `i3-msg -t get_tree` (`app_id` or `class`) |
   | niri | `niri msg focused-window` |
   | X11 | `xprop WM_CLASS`, then click the window |

   Steam games are usually `steam_app_<id>`. Proton games under gamescope are `gamescope`. Rules are regular expressions: `^steam_app_.*$` matches all Steam games.
3. **Rules are checked in order**, and the first match wins. Put specific rules above general ones.
4. **Picked a profile by hand?** It stays until you focus a window that a rule maps to a different profile. Focusing a window that maps to the same profile doesn't switch back.

### It switches back to the wrong profile

Windows that no rule matches go to **Other windows** (`fallback` in `config.toml`). Set it to the profile you want by default.

---

## Top screen and dials

| Symptom | Cause / fix |
|---|---|
| No volume bar, or the left dial does nothing | Needs PipeWire (`wpctl`) or PulseAudio (`pactl`). Check that `wpctl get-volume @DEFAULT_AUDIO_SINK@` works in a terminal. |
| The volume changes on the wrong device | The dial controls the **default** output. Change the default in your sound settings. |
| No "now playing" line | Needs `playerctl` and a player with MPRIS support. Browsers need media controls enabled. Test with `playerctl metadata`. |
| Wrong clock format | Settings → Clock format uses strftime: `%H:%M` (24 h), `%I:%M %p` (12 h). |
| Volume jumps too far or not far enough | Settings → Volume step (1–10 % per click) |
| Holding the right dial and turning doesn't switch profile | Keep the dial pressed *while* turning. A press and release on its own returns to the start page. |

---

## Wallpaper theme

### "No wallpaper found"

The app detects the wallpaper through **noctalia, swww, hyprpaper and GNOME**. For anything else, set a command that prints the wallpaper's path in **Settings → Wallpaper theme**:

```toml
[wallpaper_theme]
command = "swww query"      # any command whose output contains the image path
```

To test it, run `galleon-deck --theme-from-wallpaper`. You can also pass an image directly: `galleon-deck --theme-from-wallpaper ~/Pictures/wall.png`.

### The theme doesn't follow wallpaper changes

Turn on **Follow wallpaper changes** (`auto = true`). The service checks about every 10 seconds, so allow a moment after a change. The profile must use the `wallpaper` theme to show the result.

### The generated colours are hard to read

Very dark or low-colour wallpapers give weak palettes. Use **Colour tweaks** in the Look panel to override single colours on top of the generated theme.

---

## The app

### It won't start

Run `galleon-deck-config` in a terminal to see the error.

| Error mentions | Fix |
|---|---|
| `Adw`, `Gtk`, `gi.require_version` | Install GTK 4 and libadwaita **1.5 or newer** with their GObject introspection data (`gir1.2-adw-1` on Debian/Ubuntu, `typelib-1_0-Adw-1` on openSUSE) |
| `tomllib` / `tomli` | Python 3.10 needs the `tomli` package. 3.11+ has it built in. |
| `command not found` | `~/.local/bin` isn't on your `PATH`. Add it, or run `~/.local/bin/galleon-deck-config`. |

### It isn't in the app menu

The launcher is `~/.local/share/applications/io.github.galleondeck.Config.desktop`. Some menus only rescan at login. Log out and back in, or run `update-desktop-database ~/.local/share/applications`.

### The preview doesn't match the deck

The preview uses the same renderer as the service, so differences usually mean the service is running an older config (a config error, or the service is stopped). See [Changes don't reach the deck](#changes-dont-reach-the-deck).

---

## Boot animation

| Symptom | Fix |
|---|---|
| It never plays | Check Settings → Boot animation → **Enabled**. It plays when the service starts (login) and when the keyboard is plugged in. It doesn't play on config changes. |
| It's too slow | Lower **Speed**, or press any key or dial to skip it |
| The logo doesn't show | Use a transparent PNG. Check the log for `boot logo:` errors and the path in `config.toml` (`logo = "~/Pictures/logo.png"`). |
| A custom GIF doesn't play | GIF, APNG and WebP are supported. Check the path under `gif =`. Large files take a moment to prepare. |

To watch it again: `systemctl --user restart galleon-deck`.

---

## Reinstalling or resetting

**Reinstall, keeping your config:**

```sh
cd galleon-deck && git pull && ./install.sh
```

**Reset to the starter config**, with a backup first:

```sh
mv ~/.config/galleon-deck ~/.config/galleon-deck.bak
./install.sh
```

**Remove everything:** `./uninstall.sh`. Add `--purge` to also delete your config. The keyboard then returns to its standalone numpad mode.

---

## Reporting a bug

[Open an issue](https://github.com/NLMP-DDHS/galleon-deck/issues) and include:

- your distro, desktop, and session type (`echo $XDG_SESSION_TYPE`)
- the output of `journalctl --user -u galleon-deck -n 100`
- the config file involved, if any
- what you did, what you expected, and what happened

← Back to [[Home]]
