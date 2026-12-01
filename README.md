# Resume Parser

A full-stack **Hybrid Resume Parser** with a FastAPI backend, accessible single-page Web UI, Python library, and CLI. Supports **PDF (`.pdf`)**, **Word (`.docx`)**, **Plain Text (`.txt`)**, and **Markdown (`.md`)** resumes.

## Features

- **Multi-format Ingestion**: Extracts normalized text and embedded hyperlinks from PDFs (`pypdf`, including `/Annots` URI links), DOCX files (`python-docx`, including paragraphs, tables, headers/footers, and hyperlink relationships), TXT, and Markdown.
- **Hybrid Extraction Engine**:
  - **Rule-Based (100% Offline)**: Regex + heuristic section segmenter extracting contact details, categorized skills, work experience (with overlapping-interval total years calculation), education (degree, institution, GPA, honors), projects, certifications, and spoken languages.
  - **Optional Gemini AI Mode**: Uses the official `google-genai` Interactions API (`gemini-4-hydrogen` default) with Pydantic structured output (`response_format`), falling back gracefully to offline rules in `hybrid` mode if no `GEMINI_API_KEY` is configured.
- **Web UI & REST API**: Drag-and-drop or paste resumes, toggle extraction mode, inspect Structured Profile / JSON / Extracted Text tabs, and copy or download parsed JSON.
- **CLI**: Parse files or stdin directly from the terminal.

## Quick Start

```bash
# Activate the virtual environment
source .venv/bin/activate

# Start the web application
./resume-parser serve --reload
```

Then open `http://127.0.0.1:8000` in your browser.

### Optional Gemini Configuration

Copy `.env.example` or export `GEMINI_API_KEY` before starting the server:

```bash
export GEMINI_API_KEY="your_api_key_here"
./resume-parser serve
```

You can also supply a key per-request in the Web UI under **Optional Gemini API Settings**.

### CLI Usage

```bash
# Hybrid mode (uses Gemini if GEMINI_API_KEY is set, otherwise offline rules)
./resume-parser parse path/to/resume.pdf

# Force offline rule-based parsing
./resume-parser parse path/to/resume.docx --mode rule_based --out parsed.json

# Read from stdin
cat resume.md | ./resume-parser parse -
```

## API Endpoints

- `GET /api/health` — Server readiness, Gemini configuration status, and supported formats.
- `GET /api/sample` — Returns a sample resume payload for quick testing.
- `POST /api/parse` — Accepts `multipart/form-data` (`file` or `text`, `mode`, optional `api_key`, optional `model`) and returns structured `ResumeData` JSON.

## Running Tests

```bash
.venv/bin/pytest -v
```
