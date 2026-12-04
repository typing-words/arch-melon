# Changelog

## Unreleased

- Closing the lid with an external monitor on no longer suspends: it turns the laptop
  screens off and everything keeps running on the external one. Opening the lid brings them
  back; unplugging the monitor with the lid closed suspends as before. `lid.conf` now has
  `HandleLidSwitchDocked=ignore` and `hyprland.lua` handles the lid switch (screens named
  `eDP-*`). Re-run `install.sh` and reboot to pick up the new `lid.conf`.
- Display settings app: `Super + Ctrl + X` opens nwg-displays (floating) to arrange
  monitors and pick resolution, refresh rate and scale with the mouse. It saves to
  `~/.config/hypr/monitors.lua` (and `workspaces.lua`), which `hyprland.lua` loads after its
  own monitor blocks; `install.sh` never overwrites them.
- Picture-in-picture (Chrome, Firefox and their relatives) floats pinned in the bottom-right
  corner and keeps the video's shape when resized, instead of opening as a tiled window.
  Recognized with the browser in English, Spanish, German or French.
- Auto HDR off (`render.cm_auto_hdr = 0`): a fullscreen HDR video (YouTube) no longer
  switches HDR screens into a mode they can't show in 8-bit, with a "not in 10-bit mode"
  warning.
- Click to focus (`follow_mouse = 2`): the keyboard stays on the window you last clicked.
  Before, leaving the mouse over a floating popup (the update window, say) sent shortcuts
  like `Ctrl + Shift + V` to it instead of the app behind, so their dialogs never opened.
- AI pill fills in as soon as Claude Code is opened after boot, instead of up to ~6 minutes
  later: the saved login expires overnight, and a new `claude-token.path` user unit now
  refreshes the pill (signal 13) the moment Claude Code renews it.

## 0.1.1

- `uninstall.sh`: deletes what arch-melon added and restores your original files from the
  oldest backup (system files only after asking). `install.sh` now records the files it
  creates in `~/.config/arch-melon/created` for this.
- Update window (`Super + Ctrl + U`, updates pill): lists the pending updates (repo and
  AUR, old → new) before yay asks for the password; "up to date" without asking at all.
- AI pill no longer disappears when the 5-hour window has not started yet.
- Every script is checked by ShellCheck on each push (GitHub Actions).

## 0.1.0

First public version.

- Hyprland (Lua config), Waybar, rofi, kitty, starship, mako, hyprlock, hypridle and Ly in
  Tokyo Night with one orange accent.
- `install.sh` for an existing Arch install: packages (Chrome, Betterbird and ccusage included), backups of replaced files, system
  files after listing them, services. Detects NetworkManager and existing login managers.
- Helper scripts: volume/brightness OSD, screen recording, OCR, night light, Keep Awake,
  pending updates, passwordless sudo on demand, Claude plan usage (optional).
- Monitors and backlight found automatically; `install.sh` pins the laptop battery in Waybar
  (device batteries like wireless mice are left out) and offers to reboot at the end.
- Clipboard history kept in RAM: never written to disk, gone at shutdown or reboot.
- Wallpapers dealt like a shuffled deck: no repeats until every image has been shown.
- Quiet bar: the updates pill (center, next to the bell) hides at zero, the AI pill hides
  without a Claude Code login. Default profile picture and wallpaper.
- Claude Code skill (`home/.claude/skills/arch-melon`) as a guide for AI agents.
