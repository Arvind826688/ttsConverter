# Changelog

All notable changes to this project are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] — 2026-12-18 (initial implementation)

### Added
- **Multi-format extraction** (`audiobook_maker.py`): PDF via PyMuPDF with
  pdfminer.six fallback; scanned-PDF detection heuristic (first 5 pages
  < 200 chars) and forced-OCR path (pdf2image + pytesseract, DPI and language
  options); EPUB via ebooklib + BeautifulSoup (script/style stripped); DOCX
  via python-docx; `.doc` via LibreOffice `soffice` when available; TXT/MD
  passthrough.
- **Cleaning pipeline** (6 passes): ligature fixes (ﬁ/ﬂ/ﬀ/ﬃ/ﬄ, dashes,
  ellipsis, NBSP); standalone page-number removal; repeating header/footer
  stripping (frequency heuristic, ≥15 occurrences); dehyphenation across
  line breaks; inline footnote marker removal (`[1]`, `^12`); CRLF/whitespace
  collapse.
- **Structure handling**: light chapter detection (heading-ish lines and
  ALL-CAPS lines); rule-based sentence splitting with abbreviation guards
  (Mr., Dr., e.g., etc.); chunking to `--max-chars` (default 4000) with
  hard-split for overlong sentences.
- **TTS engines**: gTTS (free web, language auto-detected via langdetect) and
  pyttsx3 (offline; SAPI5/NSSpeech/eSpeak; voice substring + rate; WAV→MP3
  via pydub).
- **Assembly**: per-chapter merges and a full-book MP3 (128 kbps) with
  title/artist ID3 tags via pydub; `manifest.json` run summary (title,
  author, language, chapter lengths); slugified output filename.
- **CLI**: `--input/--outdir/--title/--author/--ocr/--dpi/--ocr-lang/
  --tts-engine/--voice/--max-chars`; stderr progress lines.
- Dependency pins in `requirements.txt`; Dependabot pip updates (weekly) —
  Pillow bumps ran green via the dependency graph
  ([run 50292887885](https://github.com/Arvind826688/ttsConverter/actions/runs/50292887885)).

### Known gaps (documented, not yet addressed)
- No test suite, no CI workflow, no LICENSE file (API `license: null`).
- `requirements.txt` omits `beautifulsoup4`, which `extract_text_epub`
  imports — EPUB extraction fails on clean installs (roadmap §4).
- Default branch is `master`; docs and tooling must target it.

[1.0.0]: https://github.com/Arvind826688/ttsConverter/releases/tag/v1.0.0
