---
type: concept
title: "systemd Automount for Removable Drives"
created: 2026-12-11
updated: 2026-12-11
tags:
  - linux
  - systemd
  - fstab
  - usb
  - cachyos
status: developing
related:
  - "[[2026-12-11-neoxero-drives-and-johnny-decimal-session]]"
---

# systemd Automount for Removable Drives

How to give a USB drive a fixed mount point (for example `/media/ExtremeSSD`) that works whether it is plugged in at boot or later, without a password prompt.

## The problem with plain fstab entries

- With no fstab entry, udisks mounts the drive at `/run/media/$USER/<label>`. The path follows the label, and a label with a space gives a path with a space.
- A plain `nofail` fstab entry is only wanted by `local-fs.target`, so it mounts at boot. After an unplug and replug it stays unmounted, and mounting it through udisks needs admin auth. Check with `systemctl show <unit>.mount -p WantedBy`.

## The pattern

```
UUID=XXXX-XXXX   /media/Name   exfat   rw,nosuid,nodev,noatime,uid=1000,gid=1000,fmask=0133,dmask=0022,iocharset=utf8,nofail,noauto,x-systemd.automount,x-systemd.idle-timeout=1min,x-systemd.device-timeout=10s   0 0
```

- `noauto,x-systemd.automount`: systemd creates an autofs trigger at boot and mounts on first access, whenever the device is present.
- `x-systemd.idle-timeout=1min`: unmounts when idle, so pulling the drive is less likely to leave a dirty filesystem (important for `ntfs3`, which refuses dirty volumes).
- `nofail` plus `x-systemd.device-timeout=10s`: boot never waits long for an absent drive.
- exFAT and NTFS have no Unix permissions; `uid`, `gid`, `fmask`, `dmask` set them (files 644 and not executable, folders 755). For `ntfs3` with `acl`, keep the existing options and just add the three automount options.

## Applying it safely

1. `findmnt --verify --tab-file /etc/fstab` on the current file, so the later check only tests your change.
2. Dated backup, append or edit the line, verify again, restore the backup automatically if the check fails.
3. `systemctl daemon-reload`, release any existing mount (`udisksctl unmount` or `systemctl stop <unit>.mount`), `systemctl start <unit>.automount`, then `ls` the path to trigger it.
4. Rollback: copy the backup back and `daemon-reload`.

## Gotcha: anything that touches the path can now stall

Accessing an automount point while the drive is unplugged blocks for the device timeout before failing. Scripts that glob `/media/*` or walk drive roots should check presence first, for example by resolving the fstab UUID and testing `/dev/disk/by-uuid/<uuid>`:

```bash
uuid="$(findmnt --tab-file /etc/fstab -no UUID --mountpoint "$root")" || return 0
[[ -z "$uuid" || -e "/dev/disk/by-uuid/$uuid" ]]
```

`findmnt --tab-file` takes a fake fstab, which makes this testable with bats.

## Sources

- systemd.mount(5), "fstab" section: `x-systemd.automount`, `x-systemd.idle-timeout`, `x-systemd.device-timeout`.
- ArchWiki: [fstab - Automount with systemd](https://wiki.archlinux.org/title/Fstab#Automount_with_systemd).
