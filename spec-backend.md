# Spec — Backend Services & APIs (spec-backend)

The CLI surface, dependencies (Python and system), and the operational
contract.

## 1. Process model

Single Python process (`python audiobook_maker.py …`); subprocess use:
- `soffice --headless --convert-to docx …` for `.doc` inputs;
- external binaries consumed via libraries: `tesseract` (pytesseract),
  `ffmpeg` (pydub).

## 2. CLI reference (`parse_args`)

| Flag | Short | Default | Meaning |
|---|---|---|---|
| `--input` | `-i` | **required** | path to PDF/EPUB/DOCX/DOC/TXT/MD |
| `--outdir` | `-o` | `audiobook_out` | output directory (created) |
| `--title` | `-t` | `Untitled Book` | ID3 title / manifest |
| `--author` | `-a` | `Unknown Author` | ID3 artist / manifest |
| `--ocr` | — | off | force the OCR path for PDFs |
| `--dpi` | — | 300 | OCR render resolution |
| `--ocr-lang` | — | `eng` | tesseract language code |
| `--tts-engine` | — | `gtts` | `gtts` or `pyttsx3` (argparse choices) |
| `--voice` | — | None | pyttsx3 voice-name substring |
| `--max-chars` | — | 4000 | chunk size ceiling |

Exit codes: `0` success · `1` any error (logged as `ERROR: <e>` on stderr).

## 3. Python dependencies (`requirements.txt`, pinned)

| Package | Role | Stage |
|---|---|---|
| PyMuPDF 1.24.9 | PDF text | extraction |
| pdfminer.six 20231228 | PDF fallback | extraction |
| pdf2image 1.17.0 | PDF→images | OCR |
| pytesseract 0.3.13 | OCR wrapper | OCR |
| Pillow 10.4.0 | images | OCR |
| python-docx 1.1.2 | DOCX | extraction |
| ebooklib 0.18 | EPUB | extraction |
| beautifulsoup4 4.12.3 | EPUB HTML→text | extraction — **missing from the file today** (roadmap §4) |
| langdetect 1.0.9 | language | pipeline |
| pydub 0.25.1 | WAV/MP3 + merge | audio |
| gTTS 2.5.3 | online TTS | synthesis |
| pyttsx3 2.98 | offline TTS | synthesis |

## 4. System dependencies

| Binary | Needed for | When |
|---|---|---|
| ffmpeg | pydub MP3 encode/merge | always (any audio output) |
| tesseract (+ lang packs) | OCR | scanned/`--ocr` PDFs |
| soffice (LibreOffice) | `.doc` conversion | `.doc` inputs |
| eSpeak NG | pyttsx3 voices on Linux | `--tts-engine pyttsx3` |

## 5. Library surface (informal — single module)

The module is importable: pure functions (`clean_text_pipeline`,
`smart_sentence_split`, `chunk_sentences`, `detect_chapters`, `slugify`,
`fix_ligatures`, …) are directly callable — that's what makes the roadmap's
first test suite cheap ([roadmap.md](roadmap.md) §1). `build_audiobook(...)` is
the programmatic entry point with the same parameters as the CLI.

## 6. Runtime services

| Service | Direction | When |
|---|---|---|
| Google Translate TTS (gTTS) | outbound HTTPS, one request per chunk | `--tts-engine gtts` (default) |
| None | — | `--tts-engine pyttsx3` (fully offline) |

No auth, no API keys anywhere ([security.md](security.md) §6).

## 7. Observability

Progress goes to **stderr** (extraction, OCR page i/N, detected language,
chapter i/N, merges, final path) — stdout stays clean for potential piping;
`manifest.json` is the machine-readable run record. Errors: `ERROR: <e>` +
exit 1.

## 8. Performance envelope

| Stage | Dominant cost |
|---|---|
| OCR | ~1–3 s/page at 300 DPI (tesseract + render) |
| gTTS | ~1 s/chunk (network) |
| pyttsx3 | CPU-bound, fast |
| Merge | full-book in-memory AudioSegment |

A 300-page book ⇒ ~40 chunks/chapter-ish scale — tens of minutes wall time,
dominated by OCR/TTS. The in-memory merge is fine at this scale
([spec-engine.md](spec-engine.md) §7).
