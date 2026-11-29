---
title: HRX — Stack and Constraints
updated: 2026-11-29
sources: [AGENTS.md, next.config.ts:5, src/proxy.ts, package.json, commit 81f1c1a]
status: current
tags: [hrx, subsystem, stack]
---

# HRX — Stack and Constraints

## Claim

As of `81f1c1a` (2026-11-24), HRX is Next.js 16 (App Router, Turbopack) + Convex, deployed as a
Docker standalone build on Coolify at `https://hrx.danhenly.com`.

| Layer | Choice | Constraint that follows |
| --- | --- | --- |
| Framework | Next.js 16 | Route-protection file is `src/proxy.ts`, not `middleware.ts` |
| Backend/DB | Convex | All backend logic lives in `convex/`; `_generated/` is never hand-edited |
| Auth | Convex Auth, Password provider + `bcryptjs` | No native modules — the Convex bundler cannot load `.node` binaries |
| Package manager | pnpm only | `npm`/`yarn` would split the lockfile |
| Lint/format | Biome | Not ESLint, not Prettier |
| Build output | `output: "standalone"` (`next.config.ts:5`) | Server features work; a static export would silently remove them |

Data access is guarded at the function level, not in the UI: `requireAuth` + `requireMembership`
for any org-scoped read, plus `requireAdmin` for writes (`convex/helpers.ts`).

## Evidence

- `AGENTS.md` — architecture, mandatory guards, anti-patterns (the canonical repo guide).
- `next.config.ts:5` — `output: "standalone"`.
- `src/proxy.ts` — exists; `src/middleware.ts` does not.
- `convex/helpers.ts` — `requireAuth` / `requireMembership` / `requireAdmin`.

## Superseded

- None.
