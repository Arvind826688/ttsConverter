# ttsConverter (Audiobook Maker)

A free-stack Python CLI (`audiobook_maker.py`) that converts PDF, EPUB, and DOCX books into MP3 audiobooks using text extraction, OCR, and TTS.

**Status:** Available (local Python CLI)

## Key Capabilities

- **Multi-Format Book Ingestion** (`audiobook_maker.py`): Supports PDF, EPUB, and DOCX inputs with OCR fallback for scanned documents.
- **TTS Audio Synthesis**: Converts extracted chapters/text into MP3 audiobook files.

## Architecture

```mermaid
flowchart LR
    Input["PDF / EPUB / DOCX"] --> Extract["Text Extraction & OCR (audiobook_maker.py)"]
    Extract --> TTS["Text-to-Speech Engine"]
    TTS --> MP3["MP3 Audiobook Output"]
```

## Quick Start

```bash
pip install -r requirements.txt
python audiobook_maker.py --help
```

## Tech Stack
- Python 3, `requirements.txt` dependencies.

## License
No license file is currently present in this repository.