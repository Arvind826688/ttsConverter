# Spec — UX (spec-ux)

CLI experience: progress, feedback, and failure communication.

## 1. Audience & shape

Solo operator converting a book they already have. One command, long-running,
with progress on stderr. No prompts, no interactivity — script-friendly.

## 2. Progress contract (stderr)

| Stage | Line |
|---|---|
| Start | `Extracting text from: <path>` |
| OCR chosen | `Using OCR path for PDF...` then `OCR: page i/N` per page |
| Fallback | `PyMuPDF failed; falling back to pdfminer.six` |
| After extraction | `Cleaning text...` |
| Language | `Detected language: en` |
| Structure | `Detecting chapters...` |
| Synthesis | `TTS Chapter i/N: <chapter title>` per chapter |
| Assembly | `Merging full audiobook...` |
| Done | `Done. Full audiobook at: <path>` |

Design rules:
- **stderr for progress, stdout untouched** — output can be piped.
- **Per-page/per-chapter granularity** — long runs never look hung.
- **The final line names the artifact** — no need to `ls` afterwards.

## 3. Error experience

| Situation | Output | Exit |
|---|---|---|
| Unsupported extension | `ERROR: Unsupported input type: .xyz` | 1 |
| Missing input file | extractor's own exception surfaced as `ERROR: …` | 1 |
| OCR without tesseract | pytesseract's error via `ERROR: …` | 1 |
| Missing ffmpeg | pydub's `Couldn't find ffmpeg…` via `ERROR: …` | 1 |
| `.doc` without soffice | `ERROR: .doc conversion requires LibreOffice 'soffice' in PATH.` | 1 |
| Bad `--tts-engine` | argparse rejection (choices) before main | 2 |
| gTTS network failure | `ERROR: <gtts error>` | 1 |

Single failure mode: anything fatal prints `ERROR: <exception>` and exits 1 —
argparse usage errors are the exception (exit 2, argparse-standard).

## 4. Feedback principles

1. **Long runs must blink** — page and chapter progress lines are the core UX
   investment (an hour-long OCR run with no output feels broken).
2. **Language is a decision point** — "Detected language" tells the operator
   what the TTS voice will be before minutes of synthesis.
3. **The manifest is the receipt** — chapter titles/lengths survive the run
   even if audio fails later.
4. **No confirmation prompts** — files in, files out; the operator chose the
   paths.

## 5. UX anti-goals (scope)

No colors/spinners, no config files, no parallel chapter synthesis (rate-
limit courtesy toward the free gTTS service), no resumable progress UI (the
roadmap's `--resume` will use file presence, not a database), no interactive
format selection.
