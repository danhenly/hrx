---
title: HRX — Wiki Index
date: 2026-11-29
repo: https://github.com/danhenly/hrx
tags: [hrx, index, dev, chief-of-staff]
status: Seeded 2026-11-29 from `AGENTS.md`, `next.config.ts`, `src/proxy.ts` and the existing HRX notes. Canonical copy; `<repo>/wiki/` is a generated mirror.
---

# HRX — Wiki Index

Dated claim store for the HRX repo. The narrative lives in the sibling notes
(`Plans/`, `Pilot/`, `Operations/`, `Reference/`) — this wiki holds the specific,
checkable facts that a session needs before touching code, each with a date and a path.

Rule: a claim that a newer commit overtook gets a new dated line and `superseded by [[...]]`,
never a silent rewrite. Pages not linked here do not exist.

## Decisions
- [[HRX — Standalone Docker build on Coolify]] — 2026-11-29 — `output: "standalone"`, never `export`

## Subsystems
- [[HRX — Stack and Constraints]] — 2026-11-29 — Next 16 / Convex / pnpm / Biome, plus the guards that must not be broken

## Problems
- [[HRX — Stale AGENTS.md in the old checkout]] — 2026-11-29 — the Oct-21 clone documented `middleware.ts` and `output: "export"`; **resolved** — clone deleted 2026-11-29

## Preferences
- One branch, one PR per stage; low/mid risk may auto-merge on green CI, high risk (payroll/tax math, schema, auth) must be flagged to Jiro — `HRX — Index`, "Working agreements".
- Never build on the VPS: `next build` / `pnpm build` / `docker build` OOM the box. Gate through `~/.hermes/scripts/hrx_ci.sh --push --wait`.

## Open questions
- ~~Which checkout is canonical?~~ **Resolved 2026-11-29:** `/workspace/hrx-audit` is the only
  checkout. `/workspace/kargulcrm-analysis/hrx` was deleted after verifying it was clean — no
  modified files, no unpushed commits, no stashes, one branch tracking `origin/main` at `847af1b`.
