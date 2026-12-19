# Research Log

Sources consulted and findings applied during the documentation restoration
(2026-12-19). Format: what was researched → what was learned → where it
landed.

## R1 — gTTS limits & chunking (validates the design)

**Sources:**
- [Google Cloud Text-to-Speech – long-form audio](https://docs.cloud.google.com/text-to-speech/docs/create-audio-text-long-audio-synthesis) (5,000-byte per-request guidance for the paid API)
- [pytesseract – PyPI](https://pypi.org/project/pytesseract/)

**Findings applied:**
- Synthesis services cap request size; the pipeline's 4000-char chunking
  (sentence-boundary greedy fill) sits safely under such limits — documented
  as the rationale in [spec-engine.md](spec-engine.md) §5.
- gTTS is a free (no-key) endpoint; failure modes are network-shaped, which
  the error doc covers ([spec-errors.md](spec-errors.md) §5) and the offline
  engine answers ([plan.md](plan.md) NFR-1).

## R2 — OCR quality practice (DPI, language)

**Sources:**
- [pytesseract.com](https://pytesseract.com/) · [Tesseract OCR](https://tesseractocr.org/) · [Nanonets – OCR with Tesseract](https://nanonets.com/blog/ocr-with-tesseract/)

**Findings applied:**
- 300 DPI is the standard starting recommendation for scanned-page OCR;
  higher DPI helps faint scans — the CLI's `--dpi 300` default and the
  troubleshooting advice ([spec-start.md](spec-start.md) §5) follow it.
- Tesseract needs language packs per `--ocr-lang` — surfaced in the
  troubleshooting table and system-requirements matrix
  ([spec-backend.md](spec-backend.md) §4).

## R3 — EPUB extraction path

**Sources:**
- In-repo code review: `ebooklib.read_epub` → `get_items()` type-9
  (DOCUMENT) → BeautifulSoup text extraction; spine/TOC fidelity unused.

**Findings applied:**
- **Found a real dependency bug:** `extract_text_epub` imports `bs4`
  (BeautifulSoup) but `requirements.txt` omits it — EPUB extraction crashes
  on clean installs. Recorded in [changelog.md](changelog.md) "Known gaps"
  and fixed on the roadmap §4 with a regression-test plan.
- Spine-order chapter fidelity (TOC-driven) recorded as the quality roadmap
  item ([roadmap.md](roadmap.md) §5, ADR-TTS-4).

## R4 — Audiobook metadata conventions

**Sources:**
- pydub export `tags={"title", "artist"}` behavior (in-repo) + common ID3
  practice.

**Findings applied:**
- 128 kbps + ID3 title/artist per chapter (chapter-scoped title) and for the
  full book — documented in [spec-data.md](spec-data.md) §4.
- Chapter-level ID3 chapter frames (mp4 chapters style) noted as a later
  nicety, not a promise ([roadmap.md](roadmap.md) §7).

## R5 — Repo-state facts (verified, not assumed)

**Sources:**
- The repository itself (API): default branch `master`; `license: null`; no
  workflow file; Dependabot pip config present; run history (Pillow bumps
  green).

**Findings applied:**
- Docs/CI target **master** ([roadmap.md](roadmap.md) §2,
  [commits.md](commits.md) §5) — a `main`-targeting workflow would never run.
- Missing LICENSE is a legal/hygiene gap with a roadmap item (§3) — the
  README/ToS state the default-copyright consequence honestly rather than
  claiming MIT.
- No tests exist: every "Implemented" claim in [plan.md](plan.md) §3 is
  marked as traced-in-source, not CI-proven — the distinction this
  documentation system maintains.

## R6 — OSS/GDPR framing with a data-egress twist

**Sources:**
- [TermsFeed – Will GDPR affect open-source projects?](https://www.termsfeed.com/blog/gdpr-open-source/)
- [GDPR.eu – privacy notice guidelines](https://gdpr.eu/privacy-notice/)

**Findings applied:**
- The distinctive fact: **the default engine ships book text to Google**. The
  privacy policy leads with that disclosure and the one-flag offline
  alternative ([privacy-policy.md](privacy-policy.md) §2–3); the ToS requires
  operators to respect the content's rights ([terms-of-service.md](terms-of-service.md) §2).

## Accuracy checks performed during restoration

- Verified the 6-pass cleaning order against `clean_text_pipeline` before
  documenting it (order is behavior: headers counted pre-dehyphenation).
- Verified the missing bs4 import against `extract_text_epub` and
  `requirements.txt` side by side.
- Verified the default branch and license state via the API instead of
  assuming `main`/MIT like sibling repos.

## Open questions raised (tracked, not decided)

1. LICENSE choice (MIT suggested to match the org) — roadmap §3.
2. Default TTS engine (gTTS today; pyttsx3 offline-default is the privacy-
   safer product decision) — flagged in [privacy-policy.md](privacy-policy.md) §9.
3. `master` → `main` branch rename — owner call, affects all tooling.
