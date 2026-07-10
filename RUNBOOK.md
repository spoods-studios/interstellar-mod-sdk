# Runbook — interstellar-mod-sdk

Modding tools, documentation, examples, and API headers for the Interstellar
Engine — the surface the community builds and ships mods against. Currently
a **dormant scaffold**: no mod tooling, API headers, or examples authored
yet. Activates at **Phase 4**, once the engine exposes a stable mod API for
layers 1-2 (data + Lua).

## Skills available here

| Skill | What it does |
|---|---|
| `/mod-sdk-start` | Auto-fires on the first turn of any session here. Reads `vault/context.md` + `vault/conventions.md`, checks `vault/decisions/` for recent entries, surfaces git status and `.planning/STATE.md` (if present), prints a compact briefing. |
| `/mod-sdk-end [--discard]` | Session close — appends `vault/learnings/sessions.md`, captures any gray-area decision to `vault/decisions/`, commits (no push). `--discard` skips all writes. |
| `gsd-*` phase-loop ceremonies (`gsd-new-milestone`, `gsd-discuss-phase`, `gsd-plan-phase`, `gsd-execute-phase`, `gsd-verify-work`, `gsd-code-review`) | Seeded once `/bootstrap-repo mod-sdk` activates this repo. |

## Lifecycle & gate tier

**Tier t3 — Standard Review** (`gate-tiers.md`). Milestone close needs a
standard `gsd-code-review` run over the SDK code and docs/examples. No
mandatory multi-vendor grid, no mandatory playtest. API breaks/wrong
examples still block; cosmetic nits don't.

**Activation flow:** `/bootstrap-repo mod-sdk` from a studio session →
`gsd-new-project` fed the PRD/Roadmap sections scoped to this repo →
`gsd-new-milestone` per the org manifest's mod-sdk slice (Phase 4, API
layers 1-2: data + Lua).

## What do I do next?

| State | Action |
|---|---|
| Repo still dormant | Nothing to do here — work starts once Phase 4 routes through `/bootstrap-repo mod-sdk`. |
| Just bootstrapped | Run `gsd-new-milestone` using the manifest's mod-sdk slice. |
| Mid-milestone | Check `.planning/STATE.md`, then run the next phase: `gsd-discuss-phase` → `gsd-plan-phase` → `gsd-execute-phase` → `gsd-verify-work`. |
| Phase complete | Standard review — `gsd-code-review`. No playtest gate at this tier. |
| Milestone slice complete | File the review record, then run `/studio-milestone status` in `studio` to write back the slice and get the `Next up:` line. |
| Session ending | `/mod-sdk-end` (or `--discard` for a purely exploratory session). |
| Unsure | Read `../studio/RUNBOOK.md`. |

## Org context

- `../studio/RUNBOOK.md` — org-wide skill catalog + current state
- `../studio/vault/project/Milestone Playbook.md` — full open → close → devblog tutorial
- `../studio/vault/project/gate-tiers.md` — full tier definitions (this repo is t3)
- Standing obligations auto-surface at every session start via the SessionStart hook — nothing to run to see them.
