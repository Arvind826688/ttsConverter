# Glossary

Terms as used in this project's documentation.

## Pipeline stages

**Extraction** — book file → raw text string (PDF/EPUB/DOCX/DOC/TXT/MD).

**OCR (Optical Character Recognition)** — rendering PDF pages to images and
recognizing text with the Tesseract engine; used for scanned PDFs.

**Scanned-PDF heuristic** — first 5 pages yielding <200 stripped characters ⇒
treat as scanned.

**Cleaning pipeline** — six ordered passes over raw text (ligatures → page
numbers → repeating headers/footers → dehyphenation → footnote markers →
whitespace).

**Ligatures** — typographic joins (ﬁ, ﬂ, ﬀ, ﬃ, ﬄ) normalized to letter
pairs so TTS pronounces words correctly.

**Dehyphenation** — joining words split across line breaks
(`trans-\nformation` → `transformation`).

**Repeating headers/footers** — short lines (4–80 chars) appearing ≥15 times,
stripped as page furniture.

**Chapter detection** — heuristic split on heading-like lines
(`chapter/section/part …`) or ALL-CAPS lines (3–60 chars).

**Sentence splitting** — rule-based `[.!?]`+whitespace split with
abbreviation guards (Mr., Dr., e.g., etc. …).

**Chunking** — packing sentences into ≤`--max-chars` (default 4000) strings
for TTS requests; overlong sentences are hard-split.

## Audio

**TTS (text-to-speech)** — text → synthesized speech audio.

**gTTS** — free Google-Translate-based TTS (network; no key); the default
engine.

**pyttsx3** — offline TTS wrapper (SAPI5/NSSpeech/eSpeak); WAV output
converted to MP3 via pydub.

**pydub** — audio library doing WAV→MP3 conversion and the merges (requires
ffmpeg).

**Merge** — concatenating part MP3s into a chapter MP3, and chapters into the
full-book MP3 (128 kbps).

**ID3 tags** — MP3 metadata (title/artist) embedded on export.

**manifest.json** — run summary: title, author, detected language, chapter
titles + char lengths.

**DPI** — dots per inch for rendering PDF pages before OCR (default 300).

**langdetect** — probabilistic language detection over the first 10k cleaned
chars; falls back to `"en"`.

**Slugify** — title → `[a-z0-9-]` filename form, fallback `"audiobook"`.

**soffice** — LibreOffice binary used to convert legacy `.doc` to `.docx`.

## Process

**Zero-egress run** — a pyttsx3-based run where no data leaves the machine
([privacy-policy.md](privacy-policy.md) §3).

**ADR** — architecture decision record ([decisions.md](decisions.md)).

**Keep a Changelog / SemVer** — changelog format and versioning policy
([changelog.md](changelog.md)).

**Dependabot** — automated dependency-bump PRs (pip ecosystem, weekly).
