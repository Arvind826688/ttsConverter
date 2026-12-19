# Spec — Data (spec-data)

Inputs, intermediate artifacts, and outputs of the pipeline.

## 1. Inputs

| Format | Extractor | Dependencies | Notes |
|---|---|---|---|
| PDF (text) | PyMuPDF (`fitz`), page-by-page `get_text("text")` | PyMuPDF | primary; falls back to pdfminer.six on any exception |
| PDF (scanned) | pdf2image → PIL images → pytesseract | + tesseract binary | triggered by `--ocr` or the <200-chars/5-pages heuristic |
| EPUB | ebooklib `read_epub` → all `ITEM_DOCUMENT` (type 9) items → BeautifulSoup text with `script`/`style` removed | ebooklib, **bs4 (missing from requirements — roadmap §4)** | chapter order = item order (spine fidelity is roadmap §5) |
| DOCX | python-docx paragraph texts joined by `\n` | python-docx | |
| DOC | best-effort LibreOffice headless convert to `.docx` (skips if output exists) | `soffice` in PATH | explicit error if unavailable |
| TXT / MD | `Path.read_text(utf-8, errors="ignore")` | — | md is treated as plain text (no markdown stripping) |
| other | `ValueError: Unsupported input type` | — | CLI exits 1 |

Detection is by **file extension** (`.pdf/.epub/.docx/.doc/.txt/.md`).

## 2. Intermediate data (in-memory)

| Stage | Shape |
|---|---|
| raw text | single string (pages joined with `\n`) |
| cleaned text | single string (pipeline of 6 passes) |
| language | 2-letter code from langdetect (first 10,000 chars), fallback `"en"` |
| chapters | list of `(title, text)` — title from the boundary line (`.title()`-cased) or `Chapter N` |
| chunks | list of strings ≤ `--max-chars` per chapter |

## 3. Outputs (`--outdir`, created if missing)

| Artifact | Name pattern | Content |
|---|---|---|
| Part MP3s (transient) | `chapter{idx:03d}_part{j:03d}.mp3` | one TTS chunk; deleted after chapter merge (best-effort unlink) |
| Chapter MP3s | `chapter{idx:03d}.mp3` | merged parts, 128 kbps, ID3 `title = "{book} - {chapter}"`, `artist = author` |
| Full audiobook | `{slugify(title)}_audiobook.mp3` | all chapters merged, 128 kbps, ID3 title/artist |
| Run manifest | `manifest.json` | `{"title", "author", "language", "chapters":[{"title","char_len"}]}` |

`slugify`: lowercase, `[^a-z0-9]+` → `-`, trim dashes, fallback `"audiobook"`.

## 4. Audio parameters

| Parameter | Value | Where |
|---|---|---|
| Chunk max chars | 4000 (CLI `--max-chars`) | sized under gTTS limits (research-log R1) |
| Bitrate | 128 kbps | pyttsx3 export + merges |
| OCR DPI | 300 (CLI `--dpi`) | pdf2image render |
| OCR language | `eng` (CLI `--ocr-lang`) | tesseract lang code |
| pyttsx3 rate | 180 wpm default; `--voice` substring match on voice name | `tts_pyttsx3` |

## 5. Data lifecycle

```
input file ──extract──▶ raw string ──clean──▶ cleaned string
        ──detect/chunk──▶ chapters + chunks ──TTS──▶ part MP3s
        ──merge──▶ chapter MP3s ──merge──▶ full MP3 ──▶ manifest.json
```

Nothing persists between runs; re-running overwrites artifacts in the same
outdir (part files are recreated deterministically, which is what a future
`--resume` will exploit — [roadmap.md](roadmap.md) §6).

## 6. Failure artifacts

- A crash mid-chapter leaves that chapter's part MP3s on disk (already-merged
  chapters remain valid) — the resume feature turns this from litter into
  progress.
- `manifest.json` is written **before** TTS begins — a failed run still
  records what the pipeline planned ([spec-errors.md](spec-errors.md) §4).

## 7. Privacy-sensitive data flow

- **gTTS sends every chunk's text to Google's translate/TTS service.** That
  is the pipeline's only egress; the pyttsx3 path has zero network
  ([privacy-policy.md](privacy-policy.md) §3). OCR is fully local (tesseract
  binary).
