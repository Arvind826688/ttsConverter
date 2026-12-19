# Play Listing — Hands-on Scenarios

Guided, self-verifying scenarios for ttsConverter. Each play: goal, steps,
expected outcome. (No automated tests exist yet — Plays 1–4 are exactly what
roadmap §1 turns into pytest cases.)

## Play 1 — Synthetic book, offline voice (the safe first run)

- **Goal:** end-to-end pipeline without network or real books.
- **Steps:**
  ```bash
  printf 'Chapter 1\nThis is a test sentence. It has a few lines.\nChapter 2\nSecond chapter text here.\n' > sample.txt
  python audiobook_maker.py -i sample.txt -o out -t "Sample" -a "Me" --tts-engine pyttsx3
  ```
- **Expected:** `out/chapter001.mp3`, `out/chapter002.mp3`,
  `out/sample_audiobook.mp3`, `out/manifest.json` (2 chapters, language
  `en`); stderr shows the stage lines.
- **Requires:** ffmpeg + an offline voice (eSpeak NG on Linux).

## Play 2 — Watch the cleaning pipeline earn its keep

- **Goal:** see raw-to-clean transformation on realistic artifacts.
- **Steps:** craft a dump with:
  - `trans-\nformation` (line-break hyphen),
  - standalone `17` lines (page numbers),
  - a footer line repeated 15×,
  - `coﬀee` (ligature), `[3]` markers.
- **Expected:** after cleaning, the hyphenated word is joined, digit lines
  and footer gone, `coffee` spelled out, `[3]` removed — visible by running
  the cleaning functions directly:
  ```python
  from audiobook_maker import clean_text_pipeline
  print(clean_text_pipeline(open("dirty.txt").read()))
  ```
- **Roadmap tie-in:** these exact cases become the first pytest suite
  ([roadmap.md](roadmap.md) §1).

## Play 3 — Catch a cleaning over-reach (operator awareness)

- **Goal:** understand the header-strip threshold.
- **Steps:** include a meaningful line (e.g. `THE END`) exactly 15 times.
- **Expected:** it's stripped too (frequency ≥15) — heuristics have false
  positives; knowing the threshold (15, length 4–80) tells you when to
  pre-process.
- **Documented limits:** [spec-engine.md](spec-engine.md) §2.

## Play 4 — Scanned PDF via OCR

- **Goal:** the OCR path end-to-end.
- **Steps:**
  ```bash
  python audiobook_maker.py -i scanned.pdf --ocr --dpi 300 --ocr-lang eng \
      -o out -t "Scanned" -a "Author"
  ```
- **Expected:** `OCR: page i/N` progress per page; audio follows; garbage
  input scans produce garbage audio (OCR quality is tesseract's, not the
  pipeline's).
- **Requires:** tesseract + language pack; ffmpeg.

## Play 5 — EPUB with the bs4 gap

- **Goal:** meet the known dependency bug.
- **Steps:** clean `requirements.txt` install → run an EPUB input.
- **Expected:** `ModuleNotFoundError: No module named 'bs4'` — install
  `beautifulsoup4` and rerun successfully. This play *is* roadmap §4's
  regression case.
- **Mechanics:** `extract_text_epub` imports BeautifulSoup
  ([spec-errors.md](spec-errors.md) §7).

## Play 6 — The offline guarantee

- **Goal:** verify zero egress with pyttsx3.
- **Steps:** disconnect network (or block python's egress) → run with
  `--tts-engine pyttsx3`.
- **Expected:** the run completes — extraction, cleaning, synthesis, merging
  are all local. Repeat with default gTTS → it fails/hangs without network
  (the documented exception).
- **Contract:** [privacy-policy.md](privacy-policy.md) §3,
  [security.md](security.md) §5.

## Play 7 — Language detection in action

- **Goal:** watch the voice change with the book.
- **Steps:** run a Spanish text sample (`Detecting language: es`) vs. English.
- **Expected:** stderr prints the detected code; gTTS uses it for the voice.
- **Boundary:** detection reads the first 10k chars only
  ([spec-i18n.md](spec-i18n.md) §1).

## Play 8 — `.doc` via LibreOffice

- **Goal:** the legacy-format path.
- **Steps:** with `soffice` installed, run a `.doc` input.
- **Expected:** `x.docx` appears beside the input, extraction proceeds from
  it. Without soffice: `ERROR: .doc conversion requires LibreOffice 'soffice'
  in PATH.` + exit 1.
- **Mechanics:** [spec-engine.md](spec-engine.md) §1.

## Play 9 — Manifest as the receipt

- **Goal:** inspect a run's plan even after failure.
- **Steps:** interrupt (Ctrl-C) during chapter synthesis → open
  `manifest.json`.
- **Expected:** title/author/language/chapter list with char lengths —
  written *before* synthesis begins ([spec-data.md](spec-data.md) §6).

## Play 10 — Contributor onboarding path

- **Goal:** clone → first change.
- **Steps:**
  1. Plays 1–3 (pure functions — no system deps needed to reason about
     them).
  2. Read [plan.md](plan.md) §2 (free/local-first, no-DRM) +
     [decisions.md](decisions.md) (ADR-TTS-1 single-file rule).
  3. Take a [roadmap.md](roadmap.md) item — §1 (tests) and §4 (bs4) are the
     highest-value starts; follow [commits.md](commits.md).
- **Exit:** roadmap §2's CI green on your change once it exists.
