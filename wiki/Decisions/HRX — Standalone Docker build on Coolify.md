---
title: HRX — Standalone Docker build on Coolify
updated: 2026-11-29
sources: [next.config.ts:5, AGENTS.md, Dockerfile, Operations/HRX Coolify Deployment Analysis]
status: current
tags: [hrx, decision, deploy]
---

# HRX — Standalone Docker build on Coolify

## Claim

As of `81f1c1a` (2026-11-24) HRX builds with `output: "standalone"` and deploys as a Docker image
on Coolify (`Dockerfile` + `nixpacks.toml` present in the repo). Server features are therefore
available — route handlers, server actions, dynamic rendering.

Switching `next.config.ts` to `output: "export"` would silently disable all of them. The older
guidance said the opposite (it told agents to *remove* export before adding server features),
which means the setting really did change at some point and the old note was not updated.

Builds never happen on the VPS: `next build` / `pnpm build` / `docker build` exhaust the box's
memory. CI is the gate — `~/.hermes/scripts/hrx_ci.sh --push --wait`, then verify the verdict
through the GitHub API.

## Evidence

- `next.config.ts:5` — `output: "standalone"`.
- `Dockerfile`, `nixpacks.toml` — container build present in the repo.
- `AGENTS.md` — anti-pattern entry: "Switching `next.config.ts` to `output: "export"` … would
  silently remove them".
- `Operations/HRX Coolify Deployment Analysis` — Coolify/Traefik topology and triage order.

## Superseded

- 2026-10-21 guidance (in the stale checkout's `AGENTS.md`) said `next.config.ts` had
  `output: "export"` and that it had to be removed. Overtaken by `81f1c1a`'s copy of `AGENTS.md`.
