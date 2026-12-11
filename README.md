# Language Detection

A Docker image that detects the language of PDF documents or text using LangDetect. For PDF output, a **PDFix SDK** license is required.

## Table of Contents

- [Language Detection](#language-detection)
  - [Getting started](#getting-started)
  - [Usage](#usage)
  - [Commands](#commands)
  - [Arguments](#arguments)
  - [Params JSON](#params-json)
  - [How it works](#how-it-works)
  - [Exit codes](#exit-codes)
  - [Examples](#examples)
  - [Help \& support](#help--support)
  - [Licenses](#licenses)

## Getting started

You need Docker installed. The first run downloads the image and may take longer than later runs.

## Usage

Mount a folder into the container and run a subcommand:

```bash
docker run --rm -v "$(pwd)":/data -w /data pdfix/detect-language:latest <command> [options]
```

## Commands

- `set-document-language`: Detect language from a PDF and set it in document metadata (PDF → PDF)
- `set-tag-language`: Detect language for filtered tags and save it on each tag (PDF → PDF)
- `set-content-language`: Detect language for filtered page content and save it as marked content (PDF → PDF)
- `detect-language`: Detect language from a TXT file and write the language code to a TXT file (TXT → TXT)

## Arguments

### PDF commands (`set-document-language`, `set-tag-language`, `set-content-language`)

| Option | Required | Type / expected value | Description |
|---|:---:|---|---|
| `--input`, `-i` | yes | Path to an existing `.pdf` file | Input PDF |
| `--output`, `-o` | yes | Path for output `.pdf` file (folder must exist) | Output PDF |
| `--params` | yes | Path to a `.json` file | Parameters of the command (see [Params JSON](#params-json)) |
| `--password` | no | String (default: empty) | Password to open a password-protected PDF |
| `--name` | no | String (PDFix account license name) | PDFix license name |
| `--key` | no | String (PDFix account license key) | PDFix license key |

### `detect-language`

| Option | Required | Type / expected value | Description |
|---|:---:|---|---|
| `--input`, `-i` | yes | Path to an existing `.txt` file | Source text file |
| `--output`, `-o` | yes | Path for output `.txt` file | Output file containing the detected language code |
| `--params` | yes | Path to a `.json` file | Parameters of the command (see [Params JSON](#params-json)) |

## Params JSON

`--params` points to a JSON array of parameter objects, as PDFix Desktop writes it. Each object has at least `name` and `value`; all params of the command are required.

| Name | Commands | Value (PDFix Desktop default) | Description |
|---|---|---|---|
| `tag_names` | `set-tag-language` | ECMAScript regex of tag names, or a template `tag_update` object (`.*`) | Tags to process |
| `object_types` | `set-content-language` | ECMAScript regex of page object types, or a template `object_update` object (`.*`) | Page objects to process |
| `max_words` | all | Whole number, at least 1 (`100`) | How many words are considered for language detection |
| `overwrite` | PDF commands | `true` or `false` (`true` for `set-document-language`, else `false`) | Overwrite already existing language |
| `default_language` | `set-tag-language`, `set-content-language` | Language code; empty uses the document language, else `en` (`en`) | Language applied when detection is not reliable (fewer than 3 words, numbers only) |

Example for `set-tag-language` (`examples/params_tag.json` without the Desktop-only fields) — only `P` tags:

```json
[
    {"name": "tag_names", "value": "^P$"},
    {"name": "max_words", "value": "100"},
    {"name": "overwrite", "value": false},
    {"name": "default_language", "value": "en"}
]
```

More examples: `examples/params_document.json`, `examples/params_tag_template.json` (template `tag_update`), `examples/params_content.json` (only text objects) and `examples/params_txt.json`.

## How it works

- LangDetect detects the language (55 languages, main code only, for example `en`) from the first `max_words` words; a result needs at least 3 words and 90 % certainty.
- `set-document-language` sets the document language from the language found on most pages; `set-tag-language` sets the language of the selected tags; `set-content-language` sets it in the page content; `detect-language` writes the code of a TXT file into a TXT file.
- Text too short for a reliable result gets `default_language`; existing languages are kept unless `overwrite`.
- **Checks before processing:** output extension (15) and folder (13), input (16 PDF, 14 TXT), params (11, 12), then the PDFix license and opening the PDF (password 31).

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | Unexpected error (`Failed to run the program:` + traceback) |
| 10 | Failed to parse arguments. Please check the usage and try again |
| 11 | Invalid regex or template. Please check the usage and try again |
| 12 | Missing or invalid parameters |
| 13 | Output folder does not exist |
| 14 | Input file must be an existing TXT file |
| 15 | Output file must be PDF document / Output file must be TXT file |
| 16 | Input file must be an existing PDF document |
| 20 | Failed to initialize PDFix SDK |
| 21 | Failed to activate PDFix SDK account |
| 22 | Failed to authorize PDFix SDK account |
| 23 | Failed to read PDF document |
| 24 | Failed to open PDF document |
| 25 | Failed to save PDF document |
| 26 | Failed to set language to PDF document |
| 27 | Failed to load template file |
| 28 | PDF document has no tags |
| 30 | No language was detected in the text |
| 31 | PDF document is password-protected. Remove the password with another action first |

## Examples

Set detected language in PDF document metadata:

```bash
docker run --rm -v "$(pwd)":/data -w /data pdfix/detect-language:latest \
  set-document-language --name "${LICENSE_NAME}" --key "${LICENSE_KEY}" \
  --input /data/input.pdf --output /data/output.pdf --params /data/params_document.json
```

Set detected language on PDF tags:

```bash
docker run --rm -v "$(pwd)":/data -w /data pdfix/detect-language:latest \
  set-tag-language --name "${LICENSE_NAME}" --key "${LICENSE_KEY}" \
  --input /data/input.pdf --output /data/output.pdf --params /data/params_tag.json
```

Set detected language on PDF page content:

```bash
docker run --rm -v "$(pwd)":/data -w /data pdfix/detect-language:latest \
  set-content-language --name "${LICENSE_NAME}" --key "${LICENSE_KEY}" \
  --input /data/input.pdf --output /data/output.pdf --params /data/params_content.json
```

Detect language from a text file and write the language code to `output.txt`:

```bash
docker run --rm -v "$(pwd)":/data -w /data pdfix/detect-language:latest \
  detect-language --input /data/input.txt --output /data/output.txt --params /data/params_txt.json
```

## Help & support

For PDFix SDK licensing or issues, contact `support@pdfix.net`.

## Licenses

- [PDFix Terms](https://pdfix.net/terms)
- [langdetect](https://github.com/Mimino666/langdetect) — [Apache 2.0](https://github.com/Mimino666/langdetect/blob/master/LICENSE)

Trial versions of the PDFix SDK may apply watermarks and redact random content in the output PDF.

