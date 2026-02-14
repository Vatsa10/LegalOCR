# LegalOCR

LegalOCR is a FastAPI-based document intelligence service for legal and enterprise records. It performs OCR, layout-aware parsing, key-value extraction, table extraction, metadata harvesting, and optional Elasticsearch indexing in a single API workflow.

## System Overview

An enterprise-grade AI document parser specialized for the Indian legal ecosystem. Built on PaddleOCR, it extracts high-accuracy text, tables, and key-value pairs from complex PDFs. Optimized for LLM/RAG applications via smart bidirectional chunking and scalable REST APIs with Elasticsearch storage.

The service exposes a unified parsing endpoint that orchestrates:

1. File validation and upload staging.
2. OCR extraction using PaddleOCR.
3. Layout detection for structural segmentation.
4. Table extraction (PDF) via Camelot.
5. Key-value extraction from raw text and layout blocks.
6. Metadata extraction (PDF properties, links, annotations, forms, TOC).
7. Chunk generation (`semantic`, `fixed`, `layout`) with chunk linkage.
8. Optional indexing into Elasticsearch for downstream search.

## Core Stack

- Python 3.10+
- FastAPI + Uvicorn
- PaddleOCR + PaddlePaddle
- PyMuPDF (`fitz`) + pdfplumber
- Camelot (`camelot-py[cv]`) for PDF table extraction
- LayoutParser (`layoutparser[effdet]`)
- Elasticsearch Python client
- Pydantic / pydantic-settings

## Repository Layout

```text
LegalOCR/
|-- app/
|   |-- api/
|   |   |-- dependencies.py
|   |   `-- routes.py
|   |-- models/
|   |   `-- document.py
|   |-- pipeline/
|   |   `-- document_pipeline.py
|   |-- services/
|   |   |-- ocr_service.py
|   |   |-- layout_service.py
|   |   |-- table_service.py
|   |   |-- kv_extraction.py
|   |   |-- metadata_service.py
|   |   `-- elasticsearch_service.py
|   |-- config.py
|   `-- main.py
|-- tests/
|-- postman/
|-- Dockerfile
|-- docker-compose.yml
|-- requirements.txt
`-- main.py
```

## API Surface

Base path: `/api/v1`

### `POST /parse`

Parses one document and returns extracted structure.

Query parameters:

- `language` (default: `en`)
- `chunking_strategy` (`semantic` | `fixed` | `layout`, default: `semantic`)
- `include_raw_text` (`true` by default)
- `include_chunks` (`true` by default)
- `store_in_elasticsearch` (`false` by default)

Multipart form-data:

- `file`: required (`pdf`, `png`, `jpg`, `jpeg`, `tiff`, `bmp`)

Response includes:

- Processing metadata (`document_id`, `processing_time_ms`, file/page stats)
- PDF metadata (`title`, `author`, encryption/forms/TOC flags)
- Key-value pairs with confidence and page references
- Extracted tables with dimensions and row payload
- Embedded data (`links`, `emails`, `phone_numbers`, `annotations`, `form_fields`)
- Optional full text (`raw_text`)
- Optional chunks with linkage (`prev_chunk_id`, `next_chunk_id`, section fields)

### `POST /search`

Executes Elasticsearch full-text search over indexed documents.

Note: documents are searchable only when parsed with `store_in_elasticsearch=true`.

### `GET /health`

Returns API health and Elasticsearch connectivity state.

### `GET /languages`

Returns supported OCR language codes and fallback mappings.

## Processing Pipeline Notes

`app/pipeline/document_pipeline.py` is the orchestration layer.

- PDF path:
  - Renders each page at 2x scale for OCR.
  - Runs OCR + layout detection per page.
  - Builds cross-page chunk linkage after page-level chunking.
  - Extracts tables and metadata from the source PDF.
- Image path:
  - Runs OCR + layout + chunking on a single page abstraction.
  - Table extraction is currently PDF-only.

## Configuration

Environment variables are defined in `.env.example` and loaded by `app/config.py`.

```env
ELASTICSEARCH_URL=http://localhost:9200
ELASTICSEARCH_INDEX=documents
OCR_LANGUAGE=en
CHUNK_SIZE=512
CHUNK_OVERLAP=0.1
USE_GPU=false
MAX_FILE_SIZE_MB=50
ALLOWED_EXTENSIONS=pdf,png,jpg,jpeg,tiff,bmp
LOG_LEVEL=INFO
```

## Local Development

### Option A: Docker Compose

```bash
docker compose up --build
```

Services:

- API: `http://localhost:8000`
- Elasticsearch: `http://localhost:9200`
- OpenAPI docs: `http://localhost:8000/docs`

### Option B: Local Runtime

1. Start Elasticsearch (local container or remote endpoint).
2. Create and activate virtual environment.
3. Install dependencies from `requirements.txt`.
4. Copy `.env.example` to `.env` and adjust values.
5. Run Uvicorn.

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
python -m uvicorn app.main:app --reload --port 8000
```

## Example Requests

Parse document:

```bash
curl -X POST "http://localhost:8000/api/v1/parse?language=en&chunking_strategy=semantic&store_in_elasticsearch=true" \
  -F "file=@document.pdf"
```

Search indexed documents:

```bash
curl -X POST "http://localhost:8000/api/v1/search" \
  -H "Content-Type: application/json" \
  -d '{"query":"contract termination", "top_k":5}'
```

## Operational Considerations

- Default max upload size is `50 MB`.
- Uploaded files are staged under `uploads/` and cleaned up after processing.
- Elasticsearch index readiness is checked during application startup.
- CORS is currently configured with permissive defaults (`*`) and should be restricted in production.