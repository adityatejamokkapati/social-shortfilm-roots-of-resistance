# Domain Docs

How the engineering skills should consume this repo's domain documentation when exploring the codebase.

## Before exploring, read these

- **`GLOSSARY.md`** at the repo root
- **`docs/adr/`**: read ADRs that touch the area you're about to work in

If any of these files don't exist, **proceed silently**. Don't flag their absence; don't suggest creating them upfront. The `/domain-modeling` skill (reached via `/grill-with-docs` and `/improve-codebase-architecture`) creates them lazily when terms or decisions actually get resolved.

## File structure

Single-context repo (this repo):

```
/
├── GLOSSARY.md
├── docs/adr/
│   ├── 0001-platform-ffi.md
│   └── 0002-background-thread-priority.md
├── docs/agents/
│   ├── issue-tracker.md
│   ├── domain.md
│   └── triage-labels.md
├── crates/
└── apps/
```

This repo is **single-context**: one product (FilmCraft), one domain, one glossary at the root. There is no `GLOSSARY-MAP.md` and no per-context glossaries.

## Current state

- `GLOSSARY.md` — **does not exist yet**; `/domain-modeling` creates it lazily once a term actually gets resolved. Do not create it speculatively.
- `docs/adr/` — **exists**. Next free number is **`0003`** (`0001-platform-ffi.md` and `0002-background-thread-priority.md` are taken).
