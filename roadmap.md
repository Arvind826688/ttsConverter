# Roadmap

Future work for **ttsConverter**, strictly within the declared scope: a
free/local pipeline converting PDF/EPUB/DOCX/TXT books into cleaned MP3
audiobooks. Items close gaps within that scope; paid TTS, voice cloning, and
GUI are plan revisions.

Legend: 🔎 researched (see [research-log.md](research-log.md)) · 🧪 test strategy known · 📄 spec exists

## Next (v1.1.0) — verification & hygiene (the current gaps)

### 1. Test suite for the pure functions 🧪
`clean_text_pipeline` (ligatures, page numbers, repeating headers,
dehyphenation, footnotes, whitespace), `smart_sentence_split` (abbreviation
guards), `chunk_sentences` (boundaries, hard-split), `detect_chapters`,
`slugify` — all pure and deterministic. `is_scanned_pdf` gets a synthetic
PDF fixture.
- Framework: pytest; target the 6-stage pipeline with real-world artifacts
  (ligature words, "trans-\nformation", repeated footer lines).
- These tests require no TTS/OCR/ffmpeg.

### 2. CI workflow 🧪📄
Install system deps (tesseract-ocr, ffmpeg, libreoffice optional) + pip
requirements; run the pure-function tests; add a **synthetic-audio smoke**
(generate 2 tiny WAV chunks with pyttsx3/espeak, merge with pydub, assert a
valid MP3 header) so the merge path is exercised without network gTTS.
- Keep the Dependabot pip bumps (already active on this repo).
- Note: default branch is **master** — workflows must target it
  ([commits.md](commits.md) §5).

### 3. LICENSE file 📄
`license: null` on the API — no LICENSE file exists. Add MIT (matching the
org's repos) or the owner's choice; without it, the "free" claim is legally
muddy for reuse.

### 4. Fix the missing dependency: `beautifulsoup4` 🧪
`extract_text_epub` imports `bs4` but `requirements.txt` omits it — EPUB
extraction crashes on a clean install. Add `beautifulsoup4==<pin>` to
requirements (one-line fix, tested by the EPUB extraction test).

## Later (v1.2.0) — quality of output

### 5. Smarter chapter detection 🧪
Current heuristics miss numbered chapters written as "1. The Beginning" and
EPUB TOC data. For EPUB, read the spine + TOC (ebooklib provides both) and
fall back to heuristics for other formats.

### 6. Long-text TTS resilience 🧪
gTTS failures mid-book lose progress. Add per-chunk retry (2×) and a
`--resume` flag that skips existing part files (they're already named
deterministically: `chapterNNN_partMMM.mp3`).

### 7. Audio niceties 📄
Silence padding between chunks/chapters, configurable bitrate, optional
per-chapter ID3 chapter tags. All pydub-level changes.

### 8. Dependency extras 📄
`requirements-ocr.txt` / extras groups so non-OCR users don't install the
tesseract stack — optional imports already support it.

## Explicitly out of scope (do not add without a plan revision)

Paid/cloud TTS providers · local neural TTS model downloads · voice cloning ·
DRM circumvention · GUI/web front end · non-book formats · batch directory
processing.

## Release checklist (every version)

1. CI green (pure-function tests + smoke) — [spec-ci.md](spec-ci.md)
2. [changelog.md](changelog.md) updated (Keep a Changelog)
3. Version noted in changelog; README status refreshed
4. [commits.md](commits.md) convention respected; docs cross-links intact
