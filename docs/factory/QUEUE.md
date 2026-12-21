# Factory queue snapshot

The operational queue lives in GitHub issue labels. This file is a reviewable snapshot
written by `factory-triage` and reported by `/factory`; implementation routines query
GitHub directly.

An unmerged update to this file must never block a later routine from seeing work. Durable
run evidence lives in one file per run under `docs/factory/runs/`.

**Dispositions**

| Disposition | Next stage |
|---|---|
| `ready-to-implement` | factory-implement picks it up |
| `ready-to-spec` | human runs factory-spec |
| `needs-info` | parked, question is on the issue |
| `wait-to-implement` | parked, blocker named below |
| `awaiting-review` | PR open, human owns it |
| `done` | merged by a human |

The corresponding live labels use the `factory:` prefix, for example
`factory:ready-to-implement` and `factory:awaiting-review`. The live issue also carries a
`factory-handoff:v1` comment with the fields needed by implementation.

---

## FQ-1: Add a persistent light and dark theme toggle
- disposition: ready-to-implement
- source: https://github.com/ciprianvradu/factory-demo/issues/1
- last_triaged: 2026-12-21
- repro: not-attempted (new feature request; no theme toggle, `prefers-color-scheme`, or `localStorage` theme logic currently exists in `app/`, `components/`, or `lib/`)
- files_expected: lib/theme.ts, lib/theme.test.ts, components/theme-toggle.tsx, app/layout.tsx, app/globals.css
- load_bearing: false
- gate_level: full
- done_when: Accessible header theme control toggles light/dark with visible focus, resolves system preference when unset, persists explicit choice in localStorage (safely handling storage failures), avoids initial theme flash, keeps both Discover and About nav links usable at 375px, new test file lib/theme.test.ts covers resolution and persistence, full gates report GREEN, and manual checks pass at 375px and 1440px.
- confidence: high
- notes: Explicitly permitted by `AUTOMATABLE` ("theme UI that stays within the existing TMDB boundary"). Keep localStorage behind a small tested helper and add a new test file without modifying `lib/tmdb.test.ts`. Avoid hiding the About nav link at 375px.

---
