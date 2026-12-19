# Decisions (Architecture Decision Records)

Significant decisions with lasting consequences, newest last. Format:
context → decision → consequences → status. Verified against the code before
recording.

---

## ADR-TTS-1: Single-file pipeline (no package split)

- **Status:** Accepted (initial design; reaffirmed 2026-12-19)
- **Context:** The pipeline has natural seams (extraction / cleaning /
  synthesis / assembly) that could be modules or a package.
- **Decision:** One file, `audiobook_maker.py` (~450 lines), stdlib + pip
  imports only; pure functions are importable directly.
- **Consequences:** (+) Clone-and-run; the whole pipeline is one read;
  pure-function testability without packaging. (−) Test imports are
  single-module (`import audiobook_maker`); growing beyond ~800 lines or
  adding a second entrypoint should trigger the packaging ADR (TTS-5).
- **Related:** [plan.md](plan.md) NFR-4.

## ADR-TTS-2: Free/local-first synthesis (gTTS or pyttsx3; no paid APIs)

- **Status:** Accepted (initial design; the project's founding constraint)
- **Context:** TTS quality/cost spectrum: paid cloud APIs > free cloud (gTTS)
  > offline engines (pyttsx3/eSpeak).
- **Decision:** Support exactly gTTS (default, no key) and pyttsx3 (offline);
  never require accounts or payment.
- **Consequences:** (+) Zero cost, no credentials, works behind no-account
  constraints; pyttsx3 gives a zero-egress path ([privacy-policy.md](privacy-policy.md)
  §2). (−) Voice quality is below paid/neural TTS; gTTS depends on an
  unversioned free service; per-chunk network calls dominate runtime.
- **Related:** [security.md](security.md) §5; [roadmap.md](roadmap.md) §6
  (resilience for the gTTS path).

## ADR-TTS-3: Marker-free cleaning heuristics over parsing

- **Status:** Accepted (initial design)
- **Context:** PDF/EPUB extraction quality varies; alternatives: per-format
  structure parsing (TOC-aware EPUB, PDF outline) vs. statistical text
  cleaning.
- **Decision:** Statistic/heuristic cleaning (frequency-based header strip,
  regex page numbers, ligature map) + heuristic chapter detection.
- **Consequences:** (+) Works across formats uniformly with no parser
  maintenance; all six passes are pure functions. (−) False positives
  (ALL-CAPS prose mistaken for chapter heads) and false negatives (numbered
  titles missed) — documented limits ([spec-engine.md](spec-engine.md) §4);
  the EPUB TOC path is the proposed quality upgrade (ADR-TTS-4).
- **Related:** [roadmap.md](roadmap.md) §5.

## ADR-TTS-4: EPUB spine/TOC chapter fidelity (PROPOSED)

- **Status:** Proposed (2026-12-19, documentation pass)
- **Context:** EPUBs carry their own chapter structure (spine order + TOC
  titles); the current pipeline ignores both and re-detects heuristically.
- **Proposal:** For EPUB inputs, build chapters from the spine + TOC via
  ebooklib; keep heuristics for PDF/DOCX/TXT.
- **Consequences:** (+) Exact chapters/titles for the most structured input
  format. (−) New ebooklib API surface to test; two chapter-detection paths
  to maintain.
- **Decision needed from:** repo owner. No action taken in this docs pass.

## ADR-TTS-5: Packaging + release tagging (PROPOSED)

- **Status:** Proposed (2026-12-19, documentation pass)
- **Context:** No `pyproject.toml`, no console script, no tags/releases.
- **Proposal:** Add `pyproject.toml` (`audiobook-maker = audiobook_maker:main`
  console script), tag `v1.0.0`, publish a GitHub release per the checklist
  ([spec-delivery.md](spec-delivery.md) §3). LICENSE first (roadmap §3) —
  publishing unlicensed code is the anti-goal.
- **Consequences:** (+) Addressable versions; `pipx install` usability.
  (−) Release process overhead.
- **Decision needed from:** repo owner. No action taken in this docs pass.

## ADR-TTS-6: Optional imports with guarded degradation

- **Status:** Accepted (initial design; reaffirmed)
- **Context:** The OCR/EPUB/TTS stacks are heavy; most users need subsets.
- **Decision:** `_optional_import` returns None on failure; callers branch
  (`is_scanned_pdf` → False; extractors raise at use time); `requirements.txt`
  still installs everything.
- **Consequences:** (+) The module imports even with partial installs;
  failure messages arrive at the stage that needs the dep. (−) Missing deps
  surface late (mid-run) — the honest fix is extras groups (roadmap §8) and
  the bs4 requirements fix (roadmap §4), which closes the one real gap found.
- **Related:** [spec-errors.md](spec-errors.md) §2.
