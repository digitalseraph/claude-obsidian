---
type: meta
title: "Wiki Index"
updated: 2026-04-07
tags:
  - meta
  - index
status: evergreen
related:
  - "[[overview]]"
  - "[[log]]"
  - "[[hot]]"
  - "[[dashboard]]"
  - "[[Wiki Map]]"
  - "[[concepts/_index]]"
  - "[[entities/_index]]"
  - "[[sources/_index]]"
  - "[[LLM Wiki Pattern]]"
  - "[[Hot Cache]]"
  - "[[Compounding Knowledge]]"
  - "[[Andrej Karpathy]]"
---

# Wiki Index

Last updated: 2026-04-28 | Total pages: 35 | Sources ingested: 2

Navigation: [[overview]] | [[log]] | [[hot]] | [[dashboard]] | [[Wiki Map]] | [[getting-started]]

---

## Concepts

- [[systemd Automount for Removable Drives]] - fstab `noauto,x-systemd.automount,idle-timeout` gives a USB drive a fixed `/media` path that survives replugs; check device presence before touching the path (status: developing)
- [[Johnny.Decimal Kebab-Case Naming and Tooling]] - kebab-case is valid JD; official `jd` CLI hard-codes a space, jdlint is configurable, a small bash `jd` works across drives (status: developing)
- [[Cloudflare Access Breaks Session-Based PWA Logins]] — Zero Trust in front of /api/* intercepts better-auth OAuth + the session-check XHR; the PWA shell hides it; fix is bypass /api*, prompt=select_account (status: developing)
- [[PDF Bank-Statement Parsing on Workers]] — unpdf newline-free blob, per-bank layouts (PNC vs Capital One), D1 ~100-param cap, PII-safe debugging method (status: developing)
- [[LLM Wiki Pattern]] — the pattern for building persistent, compounding knowledge bases using LLMs (status: mature)
- [[Hot Cache]] — ~500-word session context file, updated after every ingest and session (status: mature)
- [[Compounding Knowledge]] — why wiki knowledge grows more valuable over time, unlike RAG (status: mature)
- [[cherry-picks]] — prioritized feature backlog from ecosystem research; 13 features to add to claude-obsidian (status: current)
- [[SVG Diagram Style Guide]] — canonical visual style for all diagrams: Space Grotesk, #0A0A0A dark theme, #E07850 accent, full design tokens (status: evergreen)
- [[Pro Hub Challenge]] — community challenge pattern for building claude-seo/claude-blog extensions; first challenge produced 6 submissions, 5 integrated in v1.9.0 (status: evergreen)
- [[Semantic Topic Clustering]] — SERP-based keyword grouping replacing paid tools; hub-spoke architecture with interactive visualization (status: evergreen)
- [[Search Experience Optimization]] — "read SERPs backwards" methodology for page-type mismatch detection and persona scoring (status: evergreen)
- [[SEO Drift Monitoring]] — "git for SEO" baseline/diff/track with 17 comparison rules and SQLite persistence (status: evergreen)
- [[DragonScale Memory]] — memory-layer spec inspired by the Heighway dragon curve; fold operator, deterministic page addresses, semantic tiling, boundary-first autoresearch (status: shipped v0.4, all four mechanisms opt-in)
- [[Persistent Wiki Artifact]]: durable Markdown page as the LLM's memory object, distinct from ephemeral chat turns (status: developing)
- [[Source-First Synthesis]]: provenance discipline; raw sources stay immutable while the wiki layer is synthesized and cited (status: developing)
- [[Query-Time Retrieval]]: wiki query path synthesizes with citations; complementary to Obsidian's in-vault search (status: developing)
- [[Founder-Hours Tracking Routine]] — scheduled Claude Code remote agent for solo-OSS weekly hour-logging; circuit breaker for the §7.3.1-style burnout failure mode (status: developing)
- [[CI Build Gotchas - Cloudflare Workers Vitest Vite]] — workerd vs @vitest/coverage-v8, wrangler Node≥22, e2e/lighthouse Worker-server pattern, jsx-a11y controlComponents, ?raw bundle bloat, git-add/.vite foot-guns (status: current)

---

## Entities

- [[Andrej Karpathy]] — AI researcher, creator of the LLM Wiki pattern, former Tesla AI director (status: developing)
- [[Ar9av-obsidian-wiki]] — multi-agent compatible LLM Wiki plugin; delta tracking manifest (status: current)
- [[Nexus-claudesidian-mcp]] — native Obsidian plugin + MCP bridge; workspace memory, task management (status: current)
- [[ballred-obsidian-claude-pkm]] — goal cascade PKM; auto-commit hooks, /adopt command (status: current)
- [[rvk7895-llm-knowledge-bases]] — 3-depth query system, Marp slides, parallel deep research (status: current)
- [[kepano-obsidian-skills]] — official skills from Obsidian creator; defuddle, obsidian-bases (status: current)
- [[Claudian-YishenTu]] — native Obsidian plugin embedding Claude Code; plan mode, @mention (status: current)
- [[Claude SEO]] — Tier 4 Claude Code skill for SEO analysis; 23 skills, 17 agents, 30 scripts at v1.9.0 (status: evergreen)

---

## Sources

- [[claude-obsidian-ecosystem-research]] — 2026-04-08 | web research across 16+ repos | 8 wiki pages created

---

## Questions

- [[How does the LLM Wiki pattern work]] — how the pattern works and why it outperforms RAG at human scale (status: developing)

---

## Comparisons

- [[Wiki vs RAG]] — when to use a wiki knowledge base versus RAG; verdict: wiki wins at <1000 pages
- [[claude-obsidian-ecosystem]] — feature matrix of 16+ Claude+Obsidian projects; where claude-obsidian wins and gaps

---

## Sessions

- [[2026-12-11-neoxero-drives-and-johnny-decimal-session]] - NeoXero: KDE Connect input capture popups (share input devices plugin), Johnny.Decimal tooling (`jd.sh`, jdlint, upstream issue #25), dev area consolidated on Samsung2Tb, ExtremeSSD rename, fstab automounts for ExtremeSSD and MyPassport
- [[2026-05-26-marietta-na-storybook-visual-regression-session]] — marietta-na: Storybook 10 + visual regression for all 17 UI primitives (73 stories, 73 PNG baselines) via `@storybook/test-runner` + `jest-image-snapshot`; master-only CI job; five Storybook gotchas; plus bonus closeouts: generic HMAC-SHA-256 webhook signature middleware + hidden source maps with no-op-when-unset Sentry uploader. Three previously open backlog items shipped same day.
- [[2026-05-24-marietta-na-drive-shortcut-file-kind-session]] — marietta-na: drive shortcut accepts file or folder + CI Actions cost cut (path filter, dist artifact share, Playwright cache) → followed by local-first pivot (husky pre-push, drop PR CI, master-only backstop, ~60-80% Actions cut); two CI gotchas (paths-filter permissions, `import.meta.env` module-load freeze)

---

## Decisions

- [[2026-04-14-community-cta-rollout]] - Skool community CTA footer added to 6 skill repos with per-tool frequency rules (status: active)
- [[2026-04-15-slides-and-release-session]] - Claude SEO v1.9.0 slides (15-slide HTML deck) + GitHub release v1.9.0 with PDF asset (status: complete)
- [[2026-04-15-release-report-session]] - Claude SEO v1.9.0 Release Report PDF: dark theme, 13 pages, WeasyPrint layout fixes, Challenge v2 added (status: complete)
- [[2026-04-14-claude-seo-v190-session]] - Claude SEO v1.9.0 Pro Hub Challenge integration: 5 submissions, 4 new skills, 4 review rounds, cybersecurity audit (status: complete)

---

## Domains

<!-- Add domain entries here after scaffold -->
