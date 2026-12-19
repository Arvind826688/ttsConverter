# Spec — CI (spec-ci)

The CI plan: what exists today (nothing), what goes in first, and why the
split between pure tests and system smoke.

## 1. Current state

- **No workflow file exists.** CI runs in the repo's history are Dependabot
  dependency-graph updates (e.g. Pillow bumps —
  [run 50292887885](https://github.com/Arvind826688/ttsConverter/actions/runs/50292887885)
  green), not a test pipeline.
- Default branch is `master` — the workflow must trigger on `master`
  ([commits.md](commits.md) §5).

## 2. Planned pipeline (roadmap §2)

```yaml
triggers:  push → master, pull_request → master, workflow_dispatch
permissions: contents: read

jobs:
  unit (python 3.10 / 3.12)
    - pip install -r requirements.txt + pytest
    - pytest tests/            # pure functions: cleaning, splitting, chunking,
                               # chapters, slugify, scanned-PDF heuristic (synthetic PDF)
  smoke (python 3.12)
    - apt: tesseract-ocr ffmpeg + espeak-ng
    - synthetic-audio smoke: pyttsx3 (or espeak direct) renders 2 tiny chunks
      → pydub merge → assert MP3 header/size → cleanup
```

## 3. Gate design

| Gate | Catches | Why separate |
|---|---|---|
| unit | cleaning/chunking/splitting regressions; missing-dep import breaks (bs4!) | fast, no system deps, no network |
| smoke | ffmpeg/pydub/pyttsx3 wiring; the merge path | needs system binaries; slower |

The split keeps the fast gate useful when system installs flap.

## 4. What CI deliberately does NOT do

- **No gTTS in CI** — network calls to Google in CI are flaky and impolite;
  the smoke uses offline synthesis only.
- **No real-OCR assertion on scanned books** — tesseract output varies by
  version; the OCR path gets a synthetic rendered-text image with an exact
  expected string (one word at high DPI is stable) or stays manual.
- **No release job** — tags are manual ([spec-delivery.md](spec-delivery.md) §3).

## 5. Test portfolio (planned — roadmap §1)

| Area | Cases (examples) |
|---|---|
| `fix_ligatures` | each mapping; idempotence |
| `remove_page_numbers` | standalone digits removed; sentences with digits kept |
| `strip_repeating_headers_footers` | 15× footer dropped; 2× kept; short lines kept |
| `dehyphenate_line_breaks` | `trans-\nformation`; hyphenated compound kept |
| `remove_footnotes_inline` | `[1]`, `[abc]`, `^12` removed; brackets with words kept |
| `collapse_whitespace` | CRLF, tabs, 5-newlines → paragraph break |
| `smart_sentence_split` | abbreviations (Mr., e.g.) kept; capital lookahead splits |
| `chunk_sentences` | exact-boundary fill; overlong sentence hard-split; empty input |
| `detect_chapters` | "Chapter 2" boundary; ALL-CAPS boundary; no boundaries ⇒ single chapter |
| `slugify` | mixed case/punctuation; empty → "audiobook" |
| `is_scanned_pdf` | synthetic text PDF (not scanned) vs. blank-image PDF (scanned) |
| EPUB extraction | minimal EPUB fixture; asserts text and the **bs4 dependency** (roadmap §4's regression guard) |

## 6. Hygiene rules (once CI exists)

1. Default branch stays green; docs-only pushes included.
2. Dependency bumps (Dependabot) run the suite — OCR-stack bumps watched as a
   set.
3. No network tests in CI ([§4](#4-what-ci-deliberately-does-not-do)).

## 7. Extending CI (proposed, not promised)

| Candidate | Value | Cost |
|---|---|---|
| lint (flake8/ruff) | style parity with the org | trivial |
| sample-book artifact cache | end-to-end OCR regression on a fixed scanned page | runner minutes + asset |
| publish workflow (PyPI) | installability | ADR-TTS-5 decision |
