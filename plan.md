# TTS — Project Plan

**ttsConverter (Audiobook Maker)** — a free-stack Python CLI
(`audiobook_maker.py`) that converts PDF, EPUB, DOCX, and TXT/MD books into
cleaned MP3 audiobooks using text extraction, OCR, and TTS.

> Status: **Implemented (single-file pipeline)** — no tests and no CI yet;
> the runtime needs system engines (Tesseract, ffmpeg) that CI can install.
> Documentation restoration includes the plan to close those gaps
> ([roadmap.md](roadmap.md)). See [decisions.md](decisions.md) for reasoning.

---

## 1. Objectives

1. **Free and local-first**: no paid TTS APIs — gTTS (free web service) or
   pyttsx3 (fully offline) carry the audio; extraction is local.
2. **Handle real books**: scanned PDFs via OCR, hyphenation, page numbers,
   repeating headers/footers, ligatures — the artifacts that make raw
   extraction sound terrible.
3. **Produce a listenable artifact**: chapter MP3s + one full-book MP3 with
   metadata, chapter detection on heading-like lines, sentence-boundary
   chunking within TTS limits.

## 2. Scope

### In scope
- Extraction: PDF (PyMuPDF → pdfminer.six fallback), scanned PDFs via OCR
  (pdf2image + pytesseract), EPUB (ebooklib + BeautifulSoup), DOCX
  (python-docx; .doc via LibreOffice), TXT/MD.
- Cleaning pipeline: ligatures, page numbers, repeating headers/footers,
  dehyphenation, inline footnote markers, whitespace collapse.
- Structure: light chapter detection; sentence splitting with abbreviation
  guards; chunking to `--max-chars` (default 4000).
- Audio: gTTS or pyttsx3 per chunk → chapter merges → full-book merge with
  title/artist tags (pydub/ffmpeg).
- CLI: input/output/title/author/ocr/dpi/lang/engine/voice/chunk options;
  `manifest.json` run summary.

### Out of scope (explicitly)
- **Paid/cloud TTS** (Azure, Google Cloud TTS paid tier, ElevenLabs) — the
  free/local constraint is the identity.
- **Voice cloning / neural TTS models** locally (large downloads).
- **EPUB→chapter-per-file exact fidelity** — chapter detection is heuristic.
- **DRM-protected inputs** — no circumvention, by policy and law.
- **GUI** — CLI only.
- **Non-book formats** (spreadsheets, slides).

## 3. Functional requirements (as implemented)

| # | Requirement | Status | Verified by |
|---|---|---|---|
| FR-1 | PDF text extraction (PyMuPDF primary, pdfminer fallback) | Implemented | code path `extract_text` |
| FR-2 | Scanned-PDF heuristic (first 5 pages < 200 chars ⇒ scanned) | Implemented | `is_scanned_pdf` |
| FR-3 | Forced OCR path with DPI + language options | Implemented | `--ocr`, `--dpi`, `--ocr-lang` |
| FR-4 | EPUB extraction (all DOCUMENT items, script/style stripped) | Implemented | `extract_text_epub` |
| FR-5 | DOCX extraction; .doc via LibreOffice if present | Implemented | `extract_text_docx`, `convert_doc_to_docx` |
| FR-6 | TXT/MD passthrough (utf-8, errors ignored) | Implemented | `read_text_file` |
| FR-7 | Cleaning pipeline (6 passes) | Implemented | `clean_text_pipeline` |
| FR-8 | Chapter detection (heading-ish lines, ALL-CAPS lines) | Implemented | `detect_chapters` |
| FR-9 | Sentence split with abbreviation guards | Implemented | `smart_sentence_split` |
| FR-10 | Chunking to max chars (hard split for overlong sentences) | Implemented | `chunk_sentences` |
| FR-11 | gTTS synthesis per chunk | Implemented | `tts_gtts` |
| FR-12 | pyttsx3 offline synthesis (WAV → MP3 via pydub) | Implemented | `tts_pyttsx3` |
| FR-13 | Chapter merge + full-book merge with tags | Implemented | `merge_mp3s` |
| FR-14 | `manifest.json` (title/author/language/chapter lens) | Implemented | `build_audiobook` |
| FR-15 | Unsupported input type rejected with error | Implemented | `extract_text` else-branch |

**Not yet verified by tests** — no test suite exists (the roadmap's first
item). "Implemented" above means traced in source, not CI-proven; the docs
distinguish this deliberately.

## 4. Non-functional requirements

| # | Requirement | Approach |
|---|---|---|
| NFR-1 | Free/local-first | gTTS (no key) or pyttsx3 (offline); extraction fully local |
| NFR-2 | Degrade gracefully | optional imports guarded (`_optional_import`); PyMuPDF→pdfminer fallback; .doc needs soffice or fails with instructions |
| NFR-3 | Operator visibility | stderr progress ("OCR: page i/N", "TTS Chapter i/N") |
| NFR-4 | Single-file portability | one script, stdlib + pip deps only |
| NFR-5 | Reproducible deps | pinned `requirements.txt` (==) |

## 5. Architecture at a glance

```mermaid
flowchart LR
    Input["PDF / EPUB / DOCX / TXT"] --> Extract["Extraction (+OCR for scanned)"]
    Extract --> Clean["Cleaning pipeline (6 passes)"]
    Clean --> Lang["Language detection (langdetect)"]
    Clean --> Chap["Chapter detection"]
    Chap --> Chunk["Sentence chunking (<=4000 chars)"]
    Chunk --> TTS["gTTS or pyttsx3"]
    TTS --> Merge["pydub merge (chapter + full) + ID3 tags"]
    Merge --> Out["MP3s + manifest.json"]
```

Details: [spec-engine.md](spec-engine.md) (pipeline stages), [spec-data.md](spec-data.md)
(outputs), [spec-backend.md](spec-backend.md) (CLI & deps).

## 6. Milestones

| Milestone | Status |
|---|---|
| M1 — Extraction (4 formats + OCR) | Implemented |
| M2 — Cleaning pipeline | Implemented |
| M3 — Chapters, chunking, TTS engines, merge, manifest | Implemented |
| M4 — Test suite (cleaning/chunking/split are pure functions — easily testable) | **Planned** — [roadmap.md](roadmap.md) §1 |
| M5 — CI (lint + unit tests + build; OCR/TTS smoke with system deps) | **Planned** — [roadmap.md](roadmap.md) §2 |
| M6 — LICENSE file + branch hygiene | **Planned** — [roadmap.md](roadmap.md) §3 |
| M7 — EPUB chapter fidelity (spine order, titles from TOC) | Proposed — [decisions.md](decisions.md) ADR-TTS-4 |

## 7. Risks & mitigations

| Risk | Mitigation |
|---|---|
| gTTS network dependency / rate limits | chunking bounds request size; pyttsx3 is the offline alternative (--tts-engine) |
| OCR quality on poor scans | DPI option (default 300); tesseract lang option; heuristics only trigger when text is absent |
| Silent `.doc` conversion failure | explicit error naming the `soffice` requirement |
| Heavy dep tree (OCR stack) for users who never OCR | optional imports guarded; requirements pins exact versions; roadmap: extras groups |
| No tests today | roadmap §1 makes the pure functions (cleaning, chunking, splitting) the first targets |
