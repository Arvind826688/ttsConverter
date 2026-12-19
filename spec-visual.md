# Spec — Visual (spec-visual)

Presentation standards: CLI progress, docs diagrams, naming.

## 1. CLI progress contract (stderr)

```
Extracting text from: book.pdf
Cleaning text...
Detected language: en
Detecting chapters...
TTS Chapter 1/12: Chapter 1
Merging full audiobook...
Done. Full audiobook at: out/my_book_audiobook.mp3
```

| Rule | Detail |
|---|---|
| Progress → stderr (`eprint`) | stdout stays clean |
| Per-unit granularity | `OCR: page i/N`, `TTS Chapter i/N: <title>` |
| Stage lines lowercase-start | consistent with the org's CLI style |
| Final line names the artifact | full path to the merged book |
| Errors | `ERROR: <exception>` on stderr, exit 1 |

## 2. File naming contract

| Artifact | Pattern |
|---|---|
| Parts | `chapter{idx:03d}_part{j:03d}.mp3` (zero-padded, deletable) |
| Chapters | `chapter{idx:03d}.mp3` |
| Full book | `{slugify(title)}_audiobook.mp3` |
| Manifest | `manifest.json` |

Zero-padding keeps chapters sorted correctly in every file browser.

## 3. Documentation diagrams

- `flowchart LR` for the pipeline (the README's original diagram, kept and
  extended with the merge/manifest stages).
- Tables over prose for stage catalogs, options, and dependency matrices.

## 4. Naming conventions

| Kind | Convention | Examples |
|---|---|---|
| Functions | snake_case | `clean_text_pipeline`, `chunk_sentences`, `tts_gtts` |
| Constants | UPPER | `LIGATURES` |
| CLI flags | kebab after `--` | `--tts-engine`, `--ocr-lang`, `--max-chars` |
| Env | none | no env vars in this pipeline |
| Docs files | kebab-case | `spec-engine.md`, `play-listing.md` |

## 5. Numbers & units

- Page/chapter indices: 1-based in user-facing output (`page 3/120`), 0-based
  internally.
- Char counts and lengths: integers, no grouping.
- Audio: bitrate always stated as `128k`; DPI as an integer.

## 6. Badges (README header)

| Badge | Source |
|---|---|
| Python | static shield (version pinned once CI defines the matrix) |
| License | TODO shield until LICENSE lands ([roadmap.md](roadmap.md) §3) |

## 7. Documentation voice

- Present tense, direct ("The pipeline strips…").
- The free/local-first identity stated in every user-facing doc; the gTTS
  network exception always named next to it ([privacy-policy.md](privacy-policy.md) §3).
- Statuses exactly: **Implemented**, **Planned**, **Proposed**, **Out of
  scope** — with "Implemented (traced in source)" distinguished from
  CI-proven until tests exist ([plan.md](plan.md) §3).
