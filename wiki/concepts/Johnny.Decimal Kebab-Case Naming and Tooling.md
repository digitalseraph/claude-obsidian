---
type: concept
title: "Johnny.Decimal Kebab-Case Naming and Tooling"
created: 2026-12-11
updated: 2026-12-11
tags:
  - johnny-decimal
  - file-organization
  - bash
  - tooling
status: developing
related:
  - "[[2026-12-11-neoxero-drives-and-johnny-decimal-session]]"
---

# Johnny.Decimal Kebab-Case Naming and Tooling

## Is kebab-case valid Johnny.Decimal?

Yes. The system is the numbers and the hierarchy: areas `NN-NN`, categories `NN`, IDs `NN.NN`, with at most 10 areas, 10 categories per area and 100 IDs per category. `30-39-dev/31-personal-code/31.01-repos` follows it.

The space after the number (`31.01 Repos`) is the convention of every example on johnnydecimal.com, not a rule. The official spec repo (`johnnydecimal/spec.johnnydecimal.com`) defines only the index file format, not folder names.

Reasons to keep hyphens: no quoting in shells and scripts, the same behavior in WSL and URLs, consistency with kebab-case repo names. One wrinkle: in `10-19-life-admin` the hyphen is both part of the number and the separator, so a parser must read the area as the first 5 characters, not "up to the first hyphen".

## Tool compatibility (December 2026)

| Tool | Kebab-case | Notes |
|---|---|---|
| Official `jd` CLI (v5.5.0, shell) | No | Matches `-name "$id" -o -name "$id *"` in `lib/nav.sh`; also one root folder per system. Follows symlinks (`find -L`). Feature request: [cli.johnnydecimal.com#25](https://github.com/johnnydecimal/cli.johnnydecimal.com/issues/25) |
| jdlint (Python, stdlib only) | Yes | Format strings are configurable: area `/#A/0-/=A/9-/*Area/`, category `/=A//#C/-/*Category/`, ID `/=A//=C/./##ID/-/*IDName/`. Multiple roots. Duplicate check is per root, so an area split across drives is not reported |
| johnnybgoode (Rust) | Yes (regex config) | Path lookup only; last change Dec 2024 |
| jdfs (C), jdd (Go) | Not checked | Early stage, or a filing daemon |

## What works on NeoXero

- `scripts/jd.sh` in claude-global, a short bash script. It globs `$root/$area{,-*}/$cat{,-*}/$id{,-*}` across the indexed drives, so `31.01` never matches `31.012`. Exactly one match prints the path; several list all and exit 2. It skips unplugged drives. A `jd` bash function cd's to the result.
- jdlint with a kebab-case config, ignoring work and private folders so their contents are never listed.

## Sources

- [johnnydecimal/cli.johnnydecimal.com](https://github.com/johnnydecimal/cli.johnnydecimal.com) README and `lib/nav.sh`.
- [SiriusStarr/jdlint](https://github.com/SiriusStarr/jdlint) `configs/README.md` (format segments).
- [johnnydecimal/spec.johnnydecimal.com](https://github.com/johnnydecimal/spec.johnnydecimal.com).
