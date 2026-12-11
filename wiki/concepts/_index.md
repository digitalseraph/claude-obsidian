---
type: meta
title: "Concepts Index"
updated: 2026-04-07
tags:
  - meta
  - index
  - concept
domain: knowledge-management
status: evergreen
related:
  - "[[index]]"
  - "[[dashboard]]"
  - "[[Wiki Map]]"
  - "[[Hot Cache]]"
  - "[[LLM Wiki Pattern]]"
  - "[[Compounding Knowledge]]"
---

# Concepts Index

Navigation: [[index]] | [[entities/_index|Entities]] | [[sources/_index|Sources]]

All concept pages — ideas, patterns, and frameworks extracted from sources.

---

## Knowledge Management

- [[LLM Wiki Pattern]] — the core architecture for persistent, compounding knowledge bases
- [[Hot Cache]] — ~500-word session context file, updated after every ingest
- [[Compounding Knowledge]] — why the wiki grows more valuable over time, unlike RAG
- [[DragonScale Memory]] — memory-layer spec: fold operator, deterministic page addresses, semantic tiling, boundary-first autoresearch (status: shipped v0.4, all four mechanisms opt-in)
- [[Persistent Wiki Artifact]]: durable Markdown page as the LLM's memory object (developing)
- [[Source-First Synthesis]]: provenance discipline for LLM wiki layers (developing)
- [[Query-Time Retrieval]]: query synthesis with citations, complementary to Obsidian search (developing)

---

## Project Operations

- [[systemd Automount for Removable Drives]] - fixed `/media` mount point for USB drives that survives replugs; safe fstab edit steps; presence check so scripts don't stall (developing)
- [[Johnny.Decimal Kebab-Case Naming and Tooling]] - kebab-case JD naming vs the official CLI, jdlint format strings, and the bash `jd` lookup (developing)
- [[Cloudflare Access Breaks Session-Based PWA Logins]] — why a better-auth OAuth app behind Cloudflare Access can't log users in until /api* is bypassed; edge-vs-app debugging via anonymous curl (developing)
- [[Founder-Hours Tracking Routine]] — scheduled remote agent that adds weekly draft rows to a project's founder-hours log; first instance is bitstub, runs Mondays 13:00 UTC (developing)

---

> [!info] Add new concepts here as they are extracted from sources.
