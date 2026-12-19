# Terms of Service

**Effective date:** 2026-12-19 · **Project:** ttsConverter (Audiobook Maker) ·
**Maintainer:** Arvind826688 (UnnatSystems)

These terms govern use of the ttsConverter **source code, documentation, and
repository services** (issues, PRs, CI). By cloning, running, or contributing,
you agree to them. **The repository currently carries no LICENSE file** —
until one is added (roadmap §3), the default copyright terms apply: all
rights reserved by the author, and your use of the code as published relies
on the author's implicit permission for personal/educational use. Adding the
LICENSE is a stated maintainer action item.

## 1. What this software is (and is not)

A **free-stack personal audiobook pipeline**: local extraction/cleaning, TTS
via a free service (gTTS) or offline (pyttsx3), MP3 assembly. It is not: a
DRM-circumvention tool, a commercial audiobook producer, or a service. You
may use it only for books/content you have the rights to process.

## 2. Content rules (the important section)

- **No DRM circumvention** — encrypted/protected ebooks are out of scope by
  design and by law; the tool will not unlock them.
- **Respect copyright** — converting a book to audio for personal use is your
  responsibility to legitimize under your jurisdiction; **do not distribute**
  generated audiobooks unless you hold the rights.
- Do not point the tool at content you are not permitted to process, and do
  not attach such content to repository issues/PRs.

## 3. Acceptable use (repository services)

- Be civil; no harassment, hate, or abuse ([GitHub Community Guidelines](https://docs.github.com/en/site-policy/github-terms/github-community-guidelines) as baseline).
- No spam, advertising, or off-topic flooding; no malicious payloads; no CI
  abuse.
- Do not upload copyrighted book excerpts as test fixtures — synthetic
  fixtures only.

The maintainer may remove content or restrict repository features for
violations.

## 4. Contributions

- Welcome within the documented scope ([plan.md](plan.md) §2) — free/local-
  first and no-DRM are load-bearing boundaries; check
  [roadmap.md](roadmap.md) and [decisions.md](decisions.md) first.
- Contribution licensing awaits the LICENSE decision (§1) — by opening a PR
  you agree your contribution will be licensed under whatever license the
  maintainer selects for the project.
- Conventions: [commits.md](commits.md); pipeline changes need tests in the
  same change once the suite exists (roadmap §1); architectural proposals go
  through an ADR entry.

## 5. Warranty and liability

Provided **"AS IS", WITHOUT WARRANTY OF ANY KIND** (and without a license
grant beyond the implicit personal-use permission noted in §1 until the
LICENSE lands); the authors are **not liable** for any claim or damages —
including OCR/extraction accuracy, TTS service availability (gTTS is a
third-party free service), and the legal consequences of what you choose to
convert ([privacy-policy.md](privacy-policy.md) §3 covers the data flow).

## 6. Availability

Best-effort, zero-SLA personal project. The default branch is `master`;
tags/releases are proposed via [decisions.md](decisions.md) ADR-TTS-5.

## 7. Third-party services

- **GitHub** hosts the project under [GitHub's Terms](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service).
- **gTTS** (when selected) sends text to Google's service under
  [Google's terms/privacy policy](https://policies.google.com/privacy).
- The software contacts nothing else ([privacy-policy.md](privacy-policy.md) §4).

## 8. Changes to these terms

Changes land as commits to this file with a new effective date and a
[changelog.md](changelog.md) note. Continued use of repository services after
a change constitutes acceptance.

## 9. Contact

Open an issue at https://github.com/Arvind826688/ttsConverter/issues.
