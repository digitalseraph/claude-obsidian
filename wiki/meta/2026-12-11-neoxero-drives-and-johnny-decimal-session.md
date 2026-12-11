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

## Plasmashell restarts (NVIDIA explicit-sync workaround)

- Symptom: the Plasma UI restarted on its own. Journal: `xdg_surface error 3: attached a buffer before configure event`, a Wayland protocol error that kills plasmashell.
- Root cause: the `__NV_DISABLE_EXPLICIT_SYNC=1` drop-in for `plasma-plasmashell.service`, added 2026-11-29 to stop the NVIDIA 580xx sync_file fd leak (KDE bug 497424). Without explicit sync, plasmashell hits the protocol error (KDE bug 507934, closed as not a bug).
- Fix: removed the drop-in. The fd leak returns, so `scripts/plasmashell-fd-check.sh` (hourly user timer) now restarts plasmashell at 70% of its open-file limit (`FD_RESTART_PCT`) instead of only warning. Commits c77c7be and 8381bab; log in `docs/system/2026-11-29-plasmashell-freeze.md`.
- Trade-off: a planned restart about once a day beats random crashes.

## Remote Control auto-start

- Set `"remoteControlAtStartup": true` in `home/dot_claude/settings.json` (commit b7c8a3a). Every new interactive Claude Code session connects to Remote Control.
- The key belongs in user `settings.json`, not `~/.claude.json`. A project `.claude/settings.json` can set `false` to turn it off for one repo; a project `true` is ignored.
- Blocked by `DISABLE_TELEMETRY`, `DO_NOT_TRACK`, `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`, `CLAUDE_CODE_DISABLE_FEATURE_FLAGS`, or a non-Anthropic `ANTHROPIC_BASE_URL`. None are set on NeoXero.
- Source: https://code.claude.com/docs/en/remote-control

## Lessons

- Read a tool's matching code before adopting it: a one-line `find -name "$id *"` decided that the official CLI was unusable here.
- An automount changes the cost of touching a path: anything that globs `/media/*` can now stall on an unplugged drive. Check device presence before access.
- `findmnt --verify --tab-file` before and after any fstab edit, with a dated backup and an automatic restore on failure.
- `udisksctl` and udisks D-Bus calls need a polkit agent; from an agent shell, fall back to the plain tool with `sudo -A`.
