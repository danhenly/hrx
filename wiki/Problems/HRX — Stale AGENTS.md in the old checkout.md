---
title: HRX — Stale AGENTS.md in the old checkout
updated: 2026-11-29
sources: [/workspace/kargulcrm-analysis/hrx/AGENTS.md, /workspace/hrx-audit/AGENTS.md, diff 2026-11-29]
status: resolved
tags: [hrx, problem, stale-docs]
---

# HRX — Stale AGENTS.md in the old checkout

## Claim

Two checkouts exist on this box and their `AGENTS.md` files disagree. `/workspace/hrx-audit`
(HEAD `81f1c1a`, 2026-11-24) is right; `/workspace/kargulcrm-analysis/hrx` (HEAD `847af1b`,
2026-10-21) is stale. An agent told to "read AGENTS.md" in the stale clone will write Next 14-era
code:

| Claim | Stale clone (Oct 21) | Current clone (Nov 24) |
| --- | --- | --- |
| Route protection | `src/middleware.ts` | `src/proxy.ts` (Next 16 renamed the convention) |
| Build output | `output: "export"` — remove it to get server features | `output: "standalone"` — never switch to `export` |
| Analytics | — | `NEXT_PUBLIC_PLAUSIBLE_DOMAIN`, unset = not rendered |

Verified against the tree, not just the docs: `src/middleware.ts` does not exist in `hrx-audit`
and `src/proxy.ts` does.

## Evidence

- `diff /workspace/kargulcrm-analysis/hrx/AGENTS.md /workspace/hrx-audit/AGENTS.md` — 5 hunks,
  all of them this table.
- `ls /workspace/hrx-audit/src/proxy.ts` — present; `src/middleware.ts` absent.
- `git -C <clone> log -1 --format='%h %ad'` — the two HEADs above.

## Superseded

- None. Fix is either deleting the stale clone or re-pulling it before use.

## Resolution

2026-11-29 — the stale clone was deleted, not re-pulled. Checked immediately before deleting:
working tree clean, no commits ahead of `origin/main` (HEAD `847af1b` was on the remote), no
stashes, a single local branch tracking the remote. `/workspace/hrx-audit` is now the only
checkout. If a second checkout is ever needed, clone it fresh rather than reviving a stale copy —
the failure mode here is silently reading an old `AGENTS.md`, which is worse than no checkout.
