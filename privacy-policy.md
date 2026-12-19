# Privacy Policy

**Effective date:** 2026-12-19 · **Project:** ttsConverter (Audiobook Maker) ·
**Maintainer:** Arvind826688 (UnnatSystems)

## 1. Scope

This policy covers the ttsConverter **software** (source, docs, CI) and its
**repository** on GitHub. The software is self-hosted — with one important
exception the reader must understand up front.

## 2. The short version — and the one exception

Running the pipeline is **local-first**: extraction, cleaning, chapter
detection happen entirely on your machine. **The default TTS engine (gTTS)
sends your book's text — in chunks — to Google's Translate/TTS service.**
If that is unacceptable for your book, use the fully offline engine:

```bash
python audiobook_maker.py --input book.pdf --tts-engine pyttsx3
```

With pyttsx3, **nothing leaves your machine at any stage**.

## 3. Data the software processes, and where it goes

| Data | Stage | Destination |
|---|---|---|
| Book text (extraction) | local | your machine's memory/disk |
| Cleaned text | local | memory |
| **Chunk text** | synthesis | **default (gTTS): Google's TTS endpoint, one request per ≤4000-char chunk** · offline (pyttsx3): nowhere |
| OCR images | local | tesseract binary, in-process |
| Filenames/titles/author | local | ID3 tags inside your MP3s, `manifest.json` in your output dir |
| No accounts, no identifiers, no telemetry | — | — |

The pipeline stores nothing beyond your output directory and logs nothing;
progress goes to your own stderr.

## 4. Third-party data flow summary

| Engine | Third parties involved | Data shared |
|---|---|---|
| gTTS (default) | Google (Translate/TTS service) | chunk text + language code, per chunk |
| pyttsx3 | none | — |
| Extraction/OCR/merging | none | — |

The browser/client has no third-party assets (there is no web surface).

## 5. Data the project's infrastructure processes (GitHub)

Repository interactions are governed by [GitHub's Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-privacy-statement).
The planned CI runs public source with **mocked/offline synthesis only** — no
book data exists in the repository to leak, and no secrets are used
(`permissions: contents: read`). Dependabot pip bumps (already active) run
against public manifests.

## 6. Sensitive-book guidance

For personal, confidential, or regulated documents:
1. Use `--tts-engine pyttsx3` (offline) — non-negotiable if the content is
   sensitive.
2. Remember OCR is local (tesseract runs on your machine) — no exposure.
3. The output MP3s are as sensitive as the input book — store them under your
   own controls.

## 7. Your rights

- **App data:** you are the controller and processor. Everything is inspectable
  (output dir) and erasable (delete `--outdir`). The only copy outside your
  machine may be transient chunks at Google — governed by
  [Google's privacy policy](https://policies.google.com/privacy) when gTTS is
  used.
- **Repository data:** for personal data in commits/issues you authored, open
  an issue and the maintainer will assist via GitHub's processes.
- The project performs no processing of personal data on behalf of its users
  ([research-log.md](research-log.md) R3 records the OSS-GDPR analysis).

## 8. Children

General-audience developer tool; no personal data is collected from anyone
by the project itself.

## 9. Changes

Material changes land as commits to this file with a new effective date and
a [changelog.md](changelog.md) note. The offline-default question (switching
the default engine to pyttsx3) is a product decision recorded on the
[roadmap](roadmap.md) quality bucket — any change ships with a policy update.

## 10. Contact

Open an issue at https://github.com/Arvind826688/ttsConverter/issues.
