# Spec — Getting Started (spec-start)

Zero to an audiobook, then zero to contributing.

## 1. Prerequisites

| Requirement | Needed for | Notes |
|---|---|---|
| Python 3 | everything | no version floor declared; 3.8+ features only are used (f-strings, pathlib) |
| pip | install | |
| **ffmpeg** | MP3 merging (pydub) | required for any output; `sudo apt-get install ffmpeg` / `choco install ffmpeg` |
| **tesseract-ocr** | OCR path only | `sudo apt-get install tesseract-ocr`; add language packs per `--ocr-lang` |
| LibreOffice (`soffice`) | `.doc` inputs only | optional; everything else works without it |
| eSpeak NG | pyttsx3 offline voices on Linux | optional (gTTS needs none of these) |
| Internet | gTTS only | pyttsx3 path is fully offline |

## 2. Install

```bash
git clone https://github.com/Arvind826688/ttsConverter.git
cd ttsConverter
pip install -r requirements.txt
```

> Known gap: `requirements.txt` omits `beautifulsoup4`, which EPUB extraction
> imports. For EPUB input today: `pip install beautifulsoup4` (roadmap §4
> fixes the file).

## 3. First audiobook (2 minutes, synthetic)

```bash
printf 'Chapter 1\nThis is a test sentence. It has a few lines.\nChapter 2\nSecond chapter text here.\n' > sample.txt
python audiobook_maker.py --input sample.txt --outdir out --title "Sample" --author "Me" --tts-engine pyttsx3
```

Output (`out/`):
- `chapter001.mp3`, `chapter002.mp3` — per-chapter audio
- `sample_audiobook.mp3` — the merged book with ID3 tags
- `manifest.json` — title/author/language/chapter summary

(The pyttsx3 path needs a working offline voice; on Linux install eSpeak NG.
gTTS works everywhere but sends text to Google.)

## 4. Typical real-book run

```bash
# text-based PDF
python audiobook_maker.py -i book.pdf -o out -t "Title" -a "Author"

# scanned PDF (OCR at 300 DPI, English)
python audiobook_maker.py -i scanned.pdf --ocr --dpi 300 --ocr-lang eng

# EPUB
python audiobook_maker.py -i book.epub -o out -t "Title" -a "Author"
```

Watch stderr for progress: extraction, cleaning, detected language, "TTS
Chapter i/N", merges.

## 5. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `ModuleNotFoundError: bs4` on EPUB | missing dep (roadmap §4) | `pip install beautifulsoup4` |
| `Couldn't find ffmpeg` | pydub can't merge | install ffmpeg, ensure it's on PATH |
| `tesseract is not installed` | OCR path without tesseract | install tesseract + language pack |
| `.doc conversion requires LibreOffice` | no `soffice` in PATH | install LibreOffice or convert to .docx first |
| gTTS `gTTSError` / network errors | Google endpoint unreachable/rate-limited | retry, or `--tts-engine pyttsx3` |
| Chapters all merged into one | no heading-like lines in the text | expected heuristic limit ([spec-engine.md](spec-engine.md) §4); roadmap §5 |
| OCR text is garbage | low-quality scan / wrong `--ocr-lang` | raise `--dpi` (400+), install the right tesseract language |
| Empty output MP3 | everything stripped as headers | lower `--max-chars` unlikely; check cleaning on your dump (Play 3) |

## 6. Contributor quick-path

1. Read [plan.md](plan.md) §2 — free/local-first and no-codegen are the
   boundaries.
2. The highest-value contributions are the roadmap's first three (tests, CI,
   LICENSE) — the pure functions are easy first targets.
3. Follow [commits.md](commits.md); keep the single-file structure unless an
   ADR approves a split ([decisions.md](decisions.md) ADR-TTS-2).
