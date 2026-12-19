# Spec — Engine (spec-engine)

The pipeline stage by stage: extraction, cleaning, structure, chunking,
synthesis, assembly.

## 1. Extraction

```mermaid
flowchart TD
    I{input ext} -->|pdf| S{scanned?}
    S -->|yes or --ocr| OCR[pdf2image + pytesseract, per-page progress]
    S -->|no| PM[PyMuPDF page.get_text]
    PM -->|exception| PMINER[pdfminer.six extract_text]
    I -->|epub| EP[ebooklib + BeautifulSoup]
    I -->|docx| DX[python-docx]
    I -->|doc| LO[LibreOffice convert then DX]
    I -->|txt/md| TX[read_text utf-8]
```

- **Scanned heuristic**: open with PyMuPDF; sum stripped text of the first
  min(5, N) pages; `< 200` chars ⇒ scanned. PyMuPDF missing ⇒ returns False
  (caller proceeds with the text path).
- **OCR**: renders pages at `--dpi` (default 300), tesseract per page with
  `--ocr-lang`, stderr progress per page, pages joined with `\n`.
- **EPUB**: iterates `book.get_items()`, keeps type 9 (DOCUMENT), strips
  `script`/`style`, extracts text with `\n` separators.
- **.doc**: converts beside the input (`x.docx`), reuses an existing converted
  file, raises with the fix if `soffice` is absent.

## 2. Cleaning pipeline (`clean_text_pipeline`, in order)

| # | Pass | What it does |
|---|---|---|
| 1 | `fix_ligatures` | ﬁ→fi, ﬂ→fl, ﬀ→ff, ﬃ→ffi, ﬄ→ffl, em/en-dash→-, …→..., NBSP→space |
| 2 | `remove_page_numbers` | strips standalone digit lines (`^\s*\d+\s*$`) |
| 3 | `strip_repeating_headers_footers` | lines of 4–80 chars appearing ≥15 times are dropped (frequency map) |
| 4 | `dehyphenate_line_breaks` | `trans-\nformation` → `transformation` (`\w+-\n\w+`) |
| 5 | `remove_footnotes_inline` | strips `[1]`/`[abc]` markers and `^12` superscript-style refs |
| 6 | `collapse_whitespace` | CRLF→LF, runs of spaces/tabs→one space, ≥3 newlines→2, strip ends |

Design note: order matters — headers/footers are counted **before**
dehyphenation merges lines, and page-number removal precedes the frequency
pass so page digits don't mask repeated footers. Each pass is a pure
function — the first test targets ([roadmap.md](roadmap.md) §1).

## 3. Language detection

`langdetect.detect(cleaned[:10000])`, fallback `"en"` on any failure. The
code feeds gTTS's `lang` parameter; tesseract language comes only from
`--ocr-lang` (detection does not choose OCR languages).

## 4. Chapter detection (`detect_chapters`)

A boundary line is:
- `^\s*(chapter|section|part)\s+[\w\divxlc]+\.?\s*$` (case-insensitive), **or**
- an ALL-CAPS line of length 3–60.

On a boundary: flush the current buffer as `(current_title, text)`, adopt the
line (title-cased) as the new title. At end: flush. No boundaries ⇒ one
chapter named "Chapter 1" containing everything.

Known limits (documented): "1. The Beginning" style headings don't match;
EPUB TOC data is unused (roadmap §5); ALL-CAPS prose paragraphs can false-
positive.

## 5. Sentence splitting & chunking

- `smart_sentence_split`: split on `[.!?]` + whitespace + lookahead for
  capital/quote/digit; negative lookbehind keeps `Mr.`, `Dr.`, `e.g.`, `i.e.`,
  `etc.`, `vs.`, `Fig.`, `Eq.`, `Ch.` … intact.
- `chunk_sentences(max_chars=4000)`: greedy fill; a sentence longer than the
  cap is hard-split into cap-sized slices; the buffer flushes at the end.
  4000 chars sits safely under gTTS request limits
  ([research-log.md](research-log.md) R1).

## 6. Synthesis

| Engine | Path | Notes |
|---|---|---|
| gTTS (default) | `gTTS(text, lang).save(mp3)` | network; no key; language from detection |
| pyttsx3 | `save_to_file(wav)` → `pydub` → MP3 128k → unlink wav | offline; `rate=180`; `--voice` substring-matches installed voice names |

Unsupported engine value → `ValueError` (argparse `choices` already
constrains it).

## 7. Assembly (`merge_mp3s`)

Sequential `AudioSegment` concatenation (`total += seg`), exported as MP3
128k with `tags={"title", "artist"}`. Two levels: parts→chapter (chapter-
scoped title), chapters→full book (book title). Empty part list ⇒
`RuntimeError("No audio parts to merge")`.

Memory note: `total += seg` accumulates the whole book in memory — acceptable
for typical books (~hours of 128k audio ≈ tens of MB); a streaming concat is
the scaling path if ever needed ([decisions.md](decisions.md) ADR-TTS-1).

## 8. Orchestration (`build_audiobook`)

mkdir outdir → extract → clean → detect language → detect chapters → write
`manifest.json` → per chapter: chunk → synthesize parts → merge chapter →
delete parts → merge full book → report path. Errors bubble to `main` →
`ERROR: …` on stderr → exit 1.
