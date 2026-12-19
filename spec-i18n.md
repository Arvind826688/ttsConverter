# Spec — i18n (spec-i18n)

Language handling, encoding, and localization posture.

## 1. Language features (functional, not cosmetic)

Unlike the org's dev-tool repos, this pipeline **has** functional language
behavior:

| Feature | Mechanism | Notes |
|---|---|---|
| Book language detection | `langdetect.detect(cleaned[:10000])` | feeds the TTS voice language |
| Fallback | `"en"` on any failure | short/empty/garbled text |
| OCR language | `--ocr-lang` (default `eng`) | operator-set; tesseract language pack must be installed |
| gTTS language | detected code passed through | gTTS supports its own lang list; an unsupported code raises |

**Boundary (documented):** detection reads only the first 10,000 cleaned
chars — a bilingual book whose tail differs from its head gets one voice for
everything. Multi-language books are out of scope ([plan.md](plan.md) §2).

## 2. What is already locale/encoding-safe

| Aspect | State |
|---|---|
| TXT/MD reading | UTF-8 with `errors="ignore"` — undecodable bytes dropped, never a crash |
| Extraction | library-mediated (PyMuPDF/ebooklib/python-docx handle their own encodings) |
| Output audio | language-agnostic bytes; ID3 tags written by pydub |
| Filenames | slugified to `[a-z0-9-]` — filesystem- and locale-safe |
| Cleaning passes | ligature/NBSP normalization *reduces* encoding variety before TTS |
| No locale API calls | no `locale.*`, no locale-dependent formatting |

## 3. Boundaries (documented, accepted)

- **langdetect is probabilistic** — short books/chapters can misdetect (e.g.
  `"en"`-bias); the detected code is printed on stderr so the operator sees
  what voice they'll get, and can't override it today (a `--lang` override is
  a roadmap nicety).
- **UI strings are English** — progress/error lines are not translated; the
  *content* language is what the pipeline adapts to.
- **Right-to-left books** — extraction preserves text; TTS rendering of RTL
  depends on the engine (gTTS handles Arabic/Hebrew langs; pyttsx3 depends on
  the installed voice).

## 4. Rules for contributors

1. Keep the 10k-char detection window and its `"en"` fallback intact — tests
   will pin both.
2. Never let cleaning passes reorder or drop non-ASCII letters (the ligature
   map touches only specific code points).
3. New user-facing strings stay English whole literals ([spec-i18n] org
   pattern).
4. Any new TTS engine must accept the detected language code explicitly.

## 5. Revisit triggers

Open an ADR before changing if: multi-language books become a target
(per-chapter language detection), voice/language override is requested, or a
GUI arrives. Estimated shape: `--lang` override + per-chapter detection pass
feeding per-chapter engines ([roadmap.md](roadmap.md) quality bucket).
