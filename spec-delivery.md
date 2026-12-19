# Spec — Delivery (spec-delivery)

Packaging, release process, and distribution.

## 1. Packaging shape

| Aspect | Value |
|---|---|
| Distribution | source repository (clone & pip install) — declared form |
| Entry point | `python audiobook_maker.py …` (single module, no package) |
| Dependencies | pinned `requirements.txt` (`==`) — reproducible, at the cost of manual bumps |
| System deps | ffmpeg (required for output), tesseract (OCR only), soffice (.doc only), eSpeak NG (pyttsx3 on Linux) |
| Python floor | none declared; code uses 3.8+-era features |

Not a wheel/package today — the single-file layout is deliberate
([decisions.md](decisions.md) ADR-TTS-2). Packaging (pyproject + console
script `audiobook-maker`) is proposed via ADR-TTS-5.

## 2. Branch & repo hygiene

| Item | State | Action |
|---|---|---|
| Default branch | **`master`** (not main) | docs/CI must target master; renaming is an owner decision (would require redirect handling) |
| LICENSE | **missing** (`license: null`) | roadmap §3 — MIT to match the org |
| `.github/dependabot.yml` | present (weekly pip ecosystem) | already bumping Pillow etc. |
| CI workflow | none yet | roadmap §2 |

## 3. Release process (checklist — proposed to start)

1. CI green (pure-function tests + synthetic-audio smoke — [spec-ci.md](spec-ci.md)).
2. [changelog.md](changelog.md) updated with date + compare link.
3. Tag `vX.Y.Z` + GitHub release with notes (changelog-derived).
4. LICENSE merged before any release claim of "free".

Current releases: none — history is the initial implementation plus
Dependabot bumps.

## 4. Compatibility

- Python: no declared floor; the code is 3.8+-safe but untested below 3.10 —
  the CI plan pins the matrix (3.10/3.12) and the docs say so honestly.
- gTTS/langdetect behavior depends on external services (Google) — network
  changes can break synthesis without any local change; the pyttsx3 path is
  the stable fallback ([spec-errors.md](spec-errors.md) §4).
- `requirements.txt` pins exact versions; Dependabot bumps arrive as PRs —
  the OCR stack (PyMuPDF/pdf2image/Pillow) moves together and should be
  bumped as a set when tesseract compatibility matters.

## 5. Deployment patterns

| Pattern | Fit |
|---|---|
| Laptop CLI (primary) | clone + pip + system binaries |
| Headless server / cron | works; use pyttsx3 to avoid network dependence, or allow gTTS egress |
| Container | docker with ffmpeg + tesseract installed; not shipped (scope) |

## 6. Artifacts inventory

| Artifact | Location |
|---|---|
| Pipeline | `audiobook_maker.py` (single module) |
| Deps | `requirements.txt`, `.github/dependabot.yml` |
| Docs | this 22-file system |
| CI | none yet (roadmap §2) |
| LICENSE | none yet (roadmap §3) |

## 7. Rollback

No published artifacts ⇒ rollback = checkout an earlier commit. Pinned
requirements make environment rollback deterministic (`pip install -r` at the
old pin set).
