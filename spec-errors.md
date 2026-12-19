# Spec — Errors (spec-errors)

Error-handling model: guard rails, fallback chains, and the failure contract.

## 1. Error taxonomy

| Layer | Kind | Mechanism |
|---|---|---|
| CLI | unsupported input extension | `ValueError` → `ERROR: …` + exit 1 |
| CLI | any fatal exception in `build_audiobook` | caught in `main` → `ERROR: <e>` + exit 1 |
| Extraction | PyMuPDF failure | fallback to pdfminer.six (logged to stderr) |
| Extraction | missing optional module | `_optional_import` returns None → caller-specific behavior (e.g. `is_scanned_pdf` returns False) |
| Extraction | `.doc` without soffice | `RuntimeError(".doc conversion requires LibreOffice 'soffice' in PATH.")` |
| OCR | tesseract missing / bad lang | pytesseract exception → fatal via main |
| Audio | ffmpeg missing | pydub exception → fatal |
| Audio | empty merge list | `RuntimeError("No audio parts to merge")` |
| Synthesis | unsupported engine value | `ValueError` (also blocked by argparse choices) |
| Detection | langdetect failure (empty/short text) | fallback `"en"` — silent, by design |

## 2. Fallback chains (the graceful-degradation ladder)

| Failure | Fallback |
|---|---|
| PyMuPDF import/extract | pdfminer.six |
| scanned detection impossible (no fitz) | assume not scanned → text path |
| langdetect fails | `"en"` |
| part-file unlink after merge | swallowed (best-effort cleanup) |

Each fallback is deliberate: the pipeline continues with reduced capability
rather than dying. The **documented trade-off**: a silently-degraded path can
produce worse output (e.g. no scanned detection ⇒ blank audiobook from a
scanned PDF) — `--ocr` exists precisely to force the right path when the
heuristic can't see.

## 3. Fatal-vs-skip boundaries

- **Fatal:** extraction impossible, cleaning is total, zero chunks, merge
  with no parts, unsupported engine/format — the run cannot produce its
  artifact.
- **Non-fatal by design:** language fallback; part-file cleanup failures.
- There is **no skip-and-continue at the chapter level** — a failing chunk
  (e.g. gTTS error) aborts the run; per-chunk retry/resume is roadmap §6.

## 4. Failure artifacts (what a crashed run leaves)

| Crash point | Left on disk |
|---|---|
| during extraction/cleaning | nothing (outdir created, empty) |
| after manifest write | `manifest.json` (the planned chapter list) |
| during chapter N synthesis | chapters 1..N-1 MP3s + chapter N's part MP3s |
| during final merge | all chapter MP3s, no full-book file |

The deterministic part-file naming is what makes the roadmap's `--resume`
feasible ([roadmap.md](roadmap.md) §6).

## 5. External-service failure modes

| Service | Failure | Current behavior |
|---|---|---|
| gTTS (Google) | network down, rate limit, 5xx | exception → run aborts at that chunk |
| langdetect | — | local |
| tesseract | binary missing / language pack missing | exception → abort |

Mitigations: pyttsx3 engine switch (offline), retry/resume on the roadmap.
The gTTS exposure is also the privacy note ([privacy-policy.md](privacy-policy.md) §3).

## 6. Message change policy

`ERROR:` lines and stderr progress strings are the operator contract; the
planned tests pin the pipeline's observable steps where behavior matters.
Wording changes ride with their asserting tests ([commits.md](commits.md) §4).

## 7. Known gaps (documented, roadmap)

| Gap | Path |
|---|---|
| Silent 10k… (n/a here) | — |
| Silent input truncation | n/a (no truncation in this pipeline) |
| No per-chunk retry / resume | roadmap §6 |
| EPUB extraction crashes without bs4 | roadmap §4 (one-line dep fix + regression test) |
| No graceful handling of DRM-protected PDFs (they look scanned) | documented as out of scope ([plan.md](plan.md) §2) — the OCR path will produce garbage text rather than fail |
