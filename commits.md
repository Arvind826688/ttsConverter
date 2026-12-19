# Commits — Convention & History

Commit conventions plus the development history grounding
[changelog.md](changelog.md).

## 1. Convention

Conventional Commits style: `type: imperative summary` (lowercase, no
trailing period, ≤72 chars). Types: `feat`, `fix`, `test`, `ci`, `docs`,
`chore`. Dependency bumps arrive via Dependabot in its own style
(`pip in /. for Pillow - Update #…` via the dependency graph).

## 2. Remote-first workflow note

Changes land via the GitHub Contents API (file-by-file commits). **This
repo's default branch is `master`** — pushes, CI triggers, and docs must
target `master` ([research-log.md](research-log.md) R5).

## 3. Verified history

### v1.0.0 — initial implementation (2026-12-18)
Single-file pipeline (`audiobook_maker.py`): extraction (PDF/OCR/EPUB/DOCX/
TXT), 6-pass cleaning, chapter detection, chunking, gTTS + pyttsx3 engines,
merges + metadata, CLI, manifest. `requirements.txt` (pinned),
`.github/dependabot.yml` (weekly pip), `.gitignore`, README (thin, since
expanded by this restoration).

### Dependency maintenance (ongoing)
Dependabot pip updates ran green via the dependency graph — e.g. Pillow
bumps ([run 50292887885](https://github.com/Arvind826688/ttsConverter/actions/runs/50292887885),
[run 50292143069](https://github.com/Arvind826688/ttsConverter/actions/runs/50292143069)).
These validate installability, not behavior (no test suite exists yet).

### Documentation restoration (2026-12-19)
`docs:` batch adding the 22-file documentation system with README
cross-links. **No CI exists to gate it** — that is itself the roadmap's
first item; until then, docs-only pushes are verified by the restoration's
own checks (file counts, source-traced claims).

## 4. Lessons encoded

1. **"Free" needs a license** — the repo ships a free-stack tool with no
   LICENSE file; the README/ToS state the default-copyright consequence
   instead of pretending MIT. Roadmap §3 closes it.
2. **Declared deps must match imports** — `bs4` is imported but not declared;
   the docs record it as a known gap with a one-line fix and a regression
   test plan ([roadmap.md](roadmap.md) §4).
3. **Pure functions first for tests** — the pipeline's cleaning/chunking/
   splitting logic is deterministic and dependency-free; the test strategy
   starts there before any TTS/OCR system dependency
   ([spec-ci.md](spec-ci.md) §5).
4. **Branch names are infrastructure** — `master` vs `main` silently
   determines whether a workflow ever runs; verified via the API rather than
   assumed ([research-log.md](research-log.md) R5).

## 5. Pending maintainer decisions (recorded, not acted on)

- LICENSE selection (MIT suggested) — roadmap §3.
- Default TTS engine (privacy-safer pyttsx3 default) — flagged in
  [privacy-policy.md](privacy-policy.md) §9.
- `master` → `main` rename — owner call, affects tooling.
- Root-level cleanliness (no stray artifacts currently) — n/a here, unlike
  sibling repos.

## 6. Documentation commits

Docs land as `docs:` commits. Docs-only batches must not touch
`audiobook_maker.py` or `requirements.txt` — there is no CI gate yet, so
review discipline (file counts, traced claims) is the guard until roadmap
§2 lands.
