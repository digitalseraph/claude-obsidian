---
type: session
title: "2026-12-11 NeoXero drives and Johnny.Decimal tooling session"
created: 2026-12-11
updated: 2026-12-11
tags:
  - session
  - neoxero
  - cachyos
  - kde
  - johnny-decimal
  - fstab
  - systemd
status: complete
related:
  - "[[systemd Automount for Removable Drives]]"
  - "[[Johnny.Decimal Kebab-Case Naming and Tooling]]"
---

# 2026-12-11 NeoXero drives and Johnny.Decimal tooling session

System work on NeoXero (CachyOS, KDE Plasma). All changes are in claude-global (`/media/Samsung2Tb/dev/projects/claude/claude-global`), logged under `docs/system/2026-12-11-*.md`.

## KDE Connect input capture popups

- Symptom: endless "Input Capture Requested - KDE Connect wants to take over the pointer and keyboard" dialogs with no action on the phone. Journal: `kdeconnectd: Couldn't create input capture session`.
- Root cause: the "Share input devices" plugin (`kdeconnect_shareinputdevices`) was enabled for the phone. It asks KWin for input capture through the InputCapture portal on every phone reconnect, and the phone reconnects often (Wi-Fi sleep).
- Fix: `kwriteconfig6 --file ~/.config/kdeconnect/<device-id>/config --group Plugins --key kdeconnect_shareinputdevicesEnabled false`, then `systemctl --user restart "dbus-:1.2-org.kde.kdeconnect@0.service"`. `kquitapp6 kdeconnectd` did not stop the D-Bus-activated daemon.
- Check: `qdbus6 org.kde.kdeconnect /modules/kdeconnect/devices/<id> org.kde.kdeconnect.device.loadedPlugins`.
- Also deleted a stale config dir for an unpaired device.

## Johnny.Decimal tooling

See [[Johnny.Decimal Kebab-Case Naming and Tooling]].

- The official `jd` CLI cannot read kebab-case folders (it hard-codes a space separator). Kept the naming; wrote `scripts/jd.sh` plus a `jd` bash function instead.
- Installed jdlint (pinned git clone, `~/.local/share/jdlint`), config in chezmoi with work and private folders ignored. First run found two stray drive-root marker files; deleted, then clean.
- Filed upstream request: johnnydecimal/cli.johnnydecimal.com#25 (configurable separator).

## Drive layout fixes

- `30-39-dev` existed on Samsung2Tb and Terabyte, against ADR 0002 (one area per drive). Terabyte held only `33.02-vms` (33G), a documented exception whose symlink was missing. Copied with the repo's `reorg-move.sh` (rsync then checksum dry run), byte totals matched, source deleted, JDex updated, index copies regenerated.
- Renamed the USB SSD label `Extreme SSD` to `ExtremeSSD` (`exfatlabel`; udisks `SetLabel` is refused by polkit from a non-session shell).
- Mounted ExtremeSSD and MyPassport as fstab automounts at `/media/<name>`. See [[systemd Automount for Removable Drives]].
- Added `SUDO_ASKPASS=/usr/bin/ksshaskpass` to `~/.bashrc` so `sudo -A` works in Konsole too.
- Committed Claude Code's own `settings.json` rewrite after three plugin installs (no hooks or MCP servers in them).

## Lessons

- Read a tool's matching code before adopting it: a one-line `find -name "$id *"` decided that the official CLI was unusable here.
- An automount changes the cost of touching a path: anything that globs `/media/*` can now stall on an unplugged drive. Check device presence before access.
- `findmnt --verify --tab-file` before and after any fstab edit, with a dated backup and an automatic restore on failure.
- `udisksctl` and udisks D-Bus calls need a polkit agent; from an agent shell, fall back to the plain tool with `sudo -A`.
