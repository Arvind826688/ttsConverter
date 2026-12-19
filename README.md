# README — ttsConverter (Audiobook Maker)

A free-stack Python CLI (`audiobook_maker.py`) that converts PDF, EPUB, DOCX,
and TXT/MD books into cleaned MP3 audiobooks using text extraction, OCR, and
TTS.

![Python](https://img.shields.io/badge/python-3-blue)
![License](https://img.shields.io/badge/license-TODO-yellow)

**Status:** Implemented (single-file pipeline; free/local-first). Tests and
CI are the top roadmap items — the docs distinguish traced-in-source from
CI-proven ([plan.md](plan.md) §3).

## Key Capabilities

- **Multi-Format Book Ingestion**: PDF (PyMuPDF, pdfminer.six fallback), OCR
  for scanned PDFs (pdf2image + pytesseract, configurable DPI/language),
  EPUB (ebooklib + BeautifulSoup), DOCX (python-docx; `.doc` via LibreOffice),
  TXT/MD.
- **Book-Cleaning Pipeline**: ligature fixes, page-number removal, repeating
  header/footer stripping, dehyphenation, footnote-marker removal, whitespace
  collapse.
- **Structure**: heuristic chapter detection; sentence splitting with
  abbreviation guards; TTS-safe chunking (default 4000 chars).
- **TTS Engines**: gTTS (free web service, auto language detection) or
  pyttsx3 (fully offline).
- **Assembly**: chapter MP3s + full-book MP3 (128 kbps) with ID3 tags;
  `manifest.json` run summary.

## Architecture

```mermaid
flowchart LR
    Input["PDF / EPUB / DOCX / TXT"] --> Extract["Extraction (+OCR for scanned)"]
    Extract --> Clean["Cleaning pipeline"]
    Clean --> Chap["Chapter detection"]
    Chap --> Chunk["Sentence chunking"]
    Chunk --> TTS["gTTS or pyttsx3"]
    TTS --> Merge["pydub merge + ID3 tags"]
    Merge --> Out["MP3s + manifest.json"]
```

## Quick Start

```bash
# system deps (for OCR + MP3 merging):
#   tesseract-ocr, ffmpeg        (Linux: sudo apt-get install tesseract-ocr ffmpeg)
pip install -r requirements.txt
python audiobook_maker.py --help
```

```bash
# typical run
python audiobook_maker.py --input book.pdf --outdir ./output \
    --title "My Book" --author "Author"

# scanned PDF
python audiobook_maker.py --input book_scanned.pdf --ocr --dpi 300

# fully offline TTS
python audiobook_maker.py --input book.epub --tts-engine pyttsx3
```

## Project Documentation

| Document | Purpose |
|---|---|
| [plan.md](plan.md) | Objectives, scope, requirements, milestones |
| [roadmap.md](roadmap.md) | Future work, in scope (tests/CI first) |
| [changelog.md](changelog.md) | Version history (Keep a Changelog) |
| [spec-engine.md](spec-engine.md) | Pipeline stages in detail |
| [spec-backend.md](spec-backend.md) | CLI options, dependencies, system requirements |
| [spec-data.md](spec-data.md) | Outputs, manifest, audio formats |
| [spec-ux.md](spec-ux.md) | CLI experience |
| [spec-delivery.md](spec-delivery.md) | Packaging & release process |
| [spec-ci.md](spec-ci.md) | CI plan (pure tests + smoke) |
| [spec-errors.md](spec-errors.md) | Error handling model |
| [spec-i18n.md](spec-i18n.md) | Localization & language detection |
| [spec-visual.md](spec-visual.md) | Output & presentation standards |
| [spec-start.md](spec-start.md) | Getting-started guide |
| [security.md](security.md) | Threat model (subprocess, network TTS) |
| [privacy-policy.md](privacy-policy.md) | Data handling (gTTS sends text to Google) |
| [terms-of-service.md](terms-of-service.md) | Usage terms |
| [research-log.md](research-log.md) | Research sources & findings |
| [glossary.md](glossary.md) | Terminology |
| [decisions.md](decisions.md) | Architecture decision records |
| [commits.md](commits.md) | Commit conventions & history |
| [play-listing.md](play-listing.md) | Hands-on scenarios |

## Tech Stack

Python 3, PyMuPDF, pdfminer.six, pdf2image, pytesseract, Pillow, python-docx,
ebooklib, BeautifulSoup, langdetect, pydub, gTTS, pyttsx3; system: Tesseract
OCR, ffmpeg, (optional) LibreOffice and eSpeak NG.

## License

Currently unlicensed (no LICENSE file) — adding one is roadmap §3. Until
then, all rights reserved by default despite the free-stack intent.
