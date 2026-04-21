# CLAUDE.md

## Project Overview

**obsidian-paperpile-sync** is a standalone Python 3 CLI script that converts PDF documents with Paperpile bibliography metadata into Obsidian-compatible Markdown notes. It extracts annotations (highlights, notes, drawings) from PDFs, fuzzy-matches them against a Paperpile JSON export, and generates Markdown files with YAML frontmatter and callout blocks.

This is **not** an Obsidian plugin. It runs independently and outputs files that can be imported into an Obsidian vault.

## Repository Structure

```
.
├── main.py              # Entire application (single file, ~308 lines)
├── settings.ini         # Runtime configuration (INI format)
├── requirements.txt     # Python dependencies
├── README.md            # User-facing documentation
├── LICENSE              # MIT License (Copyright 2023 Nick McCarthy)
└── CLAUDE.md            # This file
```

## How to Run

```bash
pip install -r requirements.txt
python3 main.py --input_dir <pdf_dir> --json_path <paperpile.json> --output_dir <output_dir> [--image_output <image_dir>]
```

- `--input_dir`: Directory containing PDF files (searched recursively)
- `--json_path`: Path to Paperpile JSON export
- `--output_dir`: Where Markdown output files are written
- `--image_output`: Optional; where extracted annotation images are saved (defaults to `output_dir`)

There are no tests, no build step, and no linter configured.

## Dependencies

| Package | Import name | Purpose |
|---------|-------------|---------|
| pymupdf | `fitz` | PDF reading and annotation extraction |
| fuzzywuzzy | `fuzzywuzzy` | Fuzzy string matching for PDF-to-JSON correlation |
| python-levenshtein | (optimizes fuzzywuzzy) | Faster string distance calculations |
| pillow | `PIL` | Image processing for annotation screenshots |
| pyyaml | (unused) | Declared in requirements.txt but never imported |

Standard library: `os`, `glob`, `json`, `datetime`, `re`, `argparse`, `configparser`.

## Architecture

The application is a single procedural script (`main.py`) with this pipeline:

```
Find PDFs (glob) → Load JSON (Paperpile export) → Fuzzy match each PDF to JSON entry
  → Extract annotations from matched PDFs → Generate YAML frontmatter + callout blocks
  → Write Markdown files + image files
```

### Key Functions in main.py

| Function | Line | Purpose |
|----------|------|---------|
| `main()` | 23 | Entry point; orchestrates the pipeline |
| `find_pdfs()` | 59 | Recursively finds `.pdf` files via `glob` |
| `load_json()` | 63 | Loads Paperpile JSON, builds citekey-indexed map |
| `fuzzy_match_filename_and_json()` | 86 | Matches PDF filenames to JSON entries using fuzzy string matching |
| `generate_frontmatter()` | 119 | Creates YAML frontmatter from bibliography metadata |
| `extract_annotation()` | 227 | Extracts annotations and images from a PDF using PyMuPDF |
| `write_annotations_to_file()` | 194 | Writes frontmatter + annotation callouts to a Markdown file |
| `create_markdown_callout()` | 190 | Generates Obsidian callout block syntax |
| `clean_string()` | 277 | Strips newlines, double spaces, and hyphenation artifacts |
| `sanitize_string()` | 82 | Defined but unused (dead code) |

### Annotation Type Mapping

| PDF Annotation Type | Obsidian Callout Type |
|---------------------|-----------------------|
| Text, FreeText | `[!note]` |
| Highlight, Underline | `[!info]` |
| StrikeOut | `[!warning]` (with `~~strikethrough~~`) |
| Square, Freehand, Circle, Arrow, Line, Ink | `[!tip]` (embedded as `![[image]]`) |

### Fuzzy Matching Logic

PDF filenames are expected in the format: `[FirstAuthor][Year] - [Title].pdf` (as exported by Paperpile to Google Drive). The script:

1. Splits the filename on `-` to extract a pseudo-citekey and title
2. Finds candidate entries in the JSON whose citekey contains the pseudo-citekey string
3. Confirms match using `fuzz.ratio()` with a 90% threshold on the title

**Known fragility**: Breaks if the filename doesn't contain a `-` before the title.

## Configuration (settings.ini)

| Key | Default | Description |
|-----|---------|-------------|
| `IMAGE_FILETYPE` | `png` | Format for extracted annotation images |
| `COLOCATE_IMAGES` | `False` | Place images alongside Markdown files (currently read but not used in logic) |
| `KEYWORDS_AS_TAGS` | `True` | Convert Paperpile keywords to `#tag` format |
| `KEYWORDS_TAG_DELIMITER` | `_` | Joins multi-word tags with this character |
| `PRINT_ERRORS_TO_CONSOLE` | `False` | Print unmatched PDFs to stdout |
| `ERROR_FILE` | `sync_errors.md` | Log file for unmatched PDFs (written to `output_dir`) |
| `VERBOSE` | `False` | Print progress for each processed PDF |

Configuration is loaded at module level (lines 12-21) via `configparser` and stored in module-level globals.

## Conventions and Patterns

- **No classes or OOP** — everything is procedural functions and module-level globals.
- **UTF-8 handling** — text is encoded/decoded with `errors='ignore'` to strip non-UTF-8 characters.
- **Output format** — Obsidian Markdown with YAML frontmatter (`---` delimiters), `> [!type]` callout syntax, and `![[path]]` wiki-link image embeds.
- **Error handling** — unmatched PDFs are collected in a list and written to an error file. A single `try/except KeyError` wraps the matching logic.
- **Image extraction** — uses PyMuPDF's `page.get_pixmap(clip=annot.rect, dpi=400)` for visual annotations, saved via Pillow.

## Known Limitations

- `sanitize_string()` (line 82) is dead code — defined but never called.
- `pyyaml` is listed in `requirements.txt` but never imported.
- `COLOCATE_IMAGES` config is read but not used in any logic.
- No tests exist.
- No input validation on PDF structure or JSON schema.
- Sequential processing only (no parallelism).
- The `clean_string()` regex on line 287 (`r'.- .'`) removes characters surrounding `- ` which may be overly aggressive.
