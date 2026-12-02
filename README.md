# CachyOS Switch — downloads

CachyOS Switch puts your CachyOS desktop into a single window on Windows, and gives
you a one-click restart into the real thing. Built for a laptop that dual-boots
CachyOS and Windows 11.

![The app](docs/app.png)

## Download

| Build | File |
|---|---|
| Portable, no install | [releases/0.1.0/CachyOS-Switch-0.1.0-portable.exe](releases/0.1.0/CachyOS-Switch-0.1.0-portable.exe) |
| Installer (per-user) | [releases/0.1.0/CachyOS-Switch-0.1.0-setup.exe](releases/0.1.0/CachyOS-Switch-0.1.0-setup.exe) |

Windows 11 x64. Requires WSL 2 with WSLg (included with Windows 11) and the
WebView2 runtime (preinstalled on Windows 11).

## Status: technical preview

The two buttons work, verified end to end on the machine it was written for. What
is **not** automated yet: the Linux side has to be provisioned once by hand. Until
the app learns to do it itself, expect two terminal commands:

```powershell
wsl --install --from-file cachyos.wsl
wsl -d cachyos -u root -- pacman -S --needed labwc waybar swaybg foot thunar fuzzel cachyos-wallpapers
```

then copy the launcher and configs from the private source repo into the distro.
If you are not the author, wait for a build that provisions itself — this one will
open a window that says "CachyOS not set up" and nothing more.

## What each button does

**Open CachyOS** nests labwc (a wlroots compositor) inside WSLg's Wayland display,
so the whole desktop — panel, wallpaper, windows — is one ordinary resizable Windows
window. Waybar provides the bar with an application launcher, a taskbar, a clock and
an exit button; Thunar and foot are a click away.

**Restart into CachyOS** reads the firmware boot entries, sets a one-shot boot
sequence to the Linux loader and reboots. One UAC prompt. Because the sequence is
one-shot, a wrong guess still boots Windows on the next start.

## Honest limits

- Technically, this is CachyOS userland on the **WSL kernel**: pacman and the
  v3-optimized repositories are real, `linux-cachyos`, sched-ext and the CachyOS
  scheduler patches are not.
- No GPU passthrough for games. Desktop compositing falls back to software rendering,
  which is fine for a browser, editor or terminal and wrong for a game.
- Clipboard does not cross reliably between the Linux window and Windows apps; WSLg
  does not hand `wlr-data-control` to a nested compositor.
- KDE Plasma was the original target and is not possible here: Plasma 6.8 removed its
  X11 session, and KWin's Wayland backend needs `linux-dmabuf` v4, which WSLg's Weston
  does not advertise. KWin exits before drawing a pixel. That is why the window shows
  labwc.
- The live CachyOS partition can never be booted inside a VM while Windows owns the
  disk. The window always runs a copy.

## Layout

```
releases/    the built binaries
docs/        screenshots
index.html   the landing page
```
