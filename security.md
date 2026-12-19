# Security (security.md)

Threat model for ttsConverter — a pipeline with **three security-relevant
surfaces**: subprocess execution (LibreOffice), a network service (gTTS), and
file writing (output dir). No auth, no parsing of untrusted network input
beyond the TTS exchange.

## 1. Security stance (plain statement)

The tool processes books the operator already possesses and writes MP3s the
operator asked for. Its notable security properties: it shells out to
LibreOffice for `.doc` inputs (with fixed argv, no shell), it sends book text
to Google when using gTTS, and it writes only inside the `--outdir` tree.

## 2. Threat model (STRIDE-lite)

| Threat | Vector | Status |
|---|---|---|
| Spoofing | n/a (no auth surface) | n/a |
| Tampering | malicious book content influencing the pipeline | **Partially mitigated** — content is only *read*; regex passes are bounded; no content is executed |
| Repudiation | no audit log | **Accepted** (local CLI) |
| Information disclosure | **gTTS sends book text to Google** | **Accepted, disclosed** — the pyttsx3 path is the offline alternative ([privacy-policy.md](privacy-policy.md) §3) |
| DoS | huge PDFs (memory in extraction/merge), OCR time | **Partially mitigated** — page-by-page OCR keeps memory bounded per page; the final merge is in-memory (documented envelope) |
| Elevation of privilege | subprocess misuse | **Mitigated** — `soffice` invoked with a fixed argv list (no `shell=True`), and only after `shutil.which` verification |
| Path manipulation | output naming | **Mitigated** — `slugify` strips everything but `[a-z0-9-]`; paths join under the operator-chosen outdir |

## 3. Subprocess surface (`.doc` conversion)

```python
subprocess.run(["soffice","--headless","--convert-to","docx", doc_path,
                "--outdir", str(Path(doc_path).parent)], check=True)
```

- **argv-list form** (no shell interpolation) — injection via crafted
  filenames cannot add flags; a filename *is* one argument.
- Pre-checked with `shutil.which("soffice")`.
- `check=True` → non-zero exit raises → clean `ERROR:` + exit 1.
- Writes land beside the input (operator's own directory).

## 4. Filesystem surface

| Operation | Guard |
|---|---|
| Output dir | created under the operator-provided `--outdir` (`mkdir parents`) |
| Artifact names | `slugify` on the title; fixed patterns for parts/chapters |
| Deletes | only the pipeline's own part MP3s (exact names it created), `unlink()` in try/except |

No input-controlled path is ever joined outside `--outdir`; there is no
extract-to-arbitrary-path capability.

## 5. Network surface (gTTS)

| Aspect | Detail |
|---|---|
| Destination | Google Translate TTS endpoint (via gTTS library) |
| Payload | chunk text (≤4000 chars) + language code |
| Frequency | one request per chunk |
| Auth | none (free tier) |
| Failure modes | network errors, rate limits → exceptions → run aborts ([spec-errors.md](spec-errors.md) §5) |

Mitigation for sensitive books: `--tts-engine pyttsx3` is fully offline. This
is the single most important privacy/security choice the operator makes, and
the docs surface it everywhere relevant.

## 6. Dependency & parsing surface

- The OCR/parse stack (PyMuPDF, pdf2image/Pillow, ebooklib, python-docx) parses
  **untrusted book files** — memory-safety depends on those libraries;
  versions are pinned and Dependabot keeps them current (Pillow bumps already
  ran green).
- `BeautifulSoup` parses EPUB XHTML with the stdlib `html.parser` (not lxml) —
  no external parser binary; content is only *text-extracted*, never rendered.
- No `eval`/`exec`/`pickle` anywhere; JSON via stdlib.

## 7. Reporting

Personal educational project — no bounty/SLA. Open an issue at
https://github.com/Arvind826688/ttsConverter/issues; for anything sensitive,
say so in the issue and the maintainer will follow up.
