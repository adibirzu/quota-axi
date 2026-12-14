# HANDOFF: quota-axi

Updated: 2026-12-14 from `main` at `d91538210dec647a1f0583a6c9bfc47a58c9c990`. Facts below were read from the repo and GitHub on that date; anything not found is marked unknown.

## Purpose
- Allow your agents to see your LLM subscription quota windows.
- Repo: adibirzu/quota-axi (public); default branch `main`.

## Done
- Latest commit on `main`: 2026-11-12 Merge pull request #1 from adibirzu/fm/cline-daily-credit
- Recent history:
  - d915382 2026-11-12 Merge pull request #1 from adibirzu/fm/cline-daily-credit
  - 18e9f54 2026-09-23 Update vitest.config.ts
  - 07ad6f9 2026-09-23 no-mistakes(document): Reformat test file; docs already current for Cline
  - 7c6c47b 2026-09-23 no-mistakes(test): Set global vitest testTimeout to 30s, fixing 5000ms spawnSync test timeouts
  - 87edaa0 2026-09-23 no-mistakes(test): Raise per-test timeouts on 4 flaky spawn-based tests to 20s

## Next
1. unknown: no NEXT.md, STATUS.md or open PR found; the owner must state the next step here.

## Branch and PR
- Base: `main` at `d91538210dec647a1f0583a6c9bfc47a58c9c990`.
- Open PRs:
  - none
- Open issues (up to 10):
  - none

## Resume
```sh
git clone https://github.com/adibirzu/quota-axi.git && cd quota-axi
pnpm install
pnpm run lint
pnpm run test
pnpm run build
```
- `pnpm run dev` runs the CLI (`tsx bin/quota-axi.ts`) and can read live credentials, refresh them and call provider APIs. Do not use it as a check: `AGENTS.md` (Development section) says provider validation must use synthetic credential stores and mocks only.
- CI workflows: ci.yml, guard-generated-files.yml, no-mistakes-required.yml, release-please.yml.

## Do not repeat
- unknown: no record of failed attempts or already-green checks was found in the repo.

## Model or lane
- Follow fleet policy: the author and the reviewer come from different model families; Adi decides merges and deploys.
- Repo-specific model rules: see `AGENTS.md` and `CLAUDE.md`.

## Pointers
- Status owner: unknown.
- Other state files present: `CHANGELOG.md`, `AGENTS.md`, `CLAUDE.md`.
- Re-check with `python3 -I <path to harness-library>/tools/hl-handoff-audit.py --check --repo <path to this checkout>`.
