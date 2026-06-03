# Extraction

`qpedia-extract` dispatches by MIME type over a registry of extractors.
Each extractor turns raw bytes into plain text (or Markdown) for the
classify and distill stages.

## Format coverage

| Format | Strategy |
|---|---|
| Plain text / Markdown / JSON / XML | Passthrough |
| PDF (text layer) | pdfium — fast, lossless direct extraction |
| PDF (scanned / image-only) | Delegated to the Marker sidecar; falls back to the sparse pdfium result if Marker is unavailable |
| DOCX / PPTX / ODT / RTF / EPUB | pandoc subprocess |
| HTML | Readability pass (`scraper`) selects the main content container, then pandoc → GFM Markdown |
| Images | Metadata floor (dimensions, filename, MIME); optional OCR + vision description when a vision-capable LLM is configured |
| Archives (zip) | Expanded into a locked folder, one child source + job per entry (with zip-slip / zip-bomb guards) |
| Audio / video | Metadata floor (format, size, duration/tags); transcription sidecar planned |

Anything with no registered extractor degrades to a terminal `tainted`
state with a `source.unsupported` audit note — re-drivable once an
extractor for its type lands. It is never silently dropped.

## PDF two-pass strategy

`PdfExtractor`:

1. Extracts the text layer via pdfium (fast, lossless).
2. If the average characters per page is below a threshold (~20), the PDF
   is treated as image-only and delegated to the **Marker sidecar**
   (`QPEDIA_MARKER_URL`).

`MarkerExtractor` only calls the remote sidecar and returns an error on
failure — it does **not** embed a `PdfExtractor` fallback (that would
create construction-time recursion). `PdfExtractor` owns the fallback: if
Marker fails, it returns the pdfium phase-1 result (sparse but not empty).

Set `QPEDIA_MARKER_PREFER=1` to route **every** PDF through Marker first
(high-fidelity Markdown for table-heavy / multi-column / formula-heavy
PDFs), with pdfium still the fallback on any sidecar error.

If `QPEDIA_MARKER_URL` is unset and a scanned PDF is uploaded, extraction
returns empty text with a warning — start the sidecar and re-enqueue.

## Image OCR + vision

For a text image (scan / screenshot) a vision-capable LLM transcribes the
text; for pictorial content it describes the image, and that becomes the
page content (metadata kept as a trailer). Auto-enables for vision-capable
providers; `QPEDIA_VISION_MODEL` overrides the model and `QPEDIA_VISION=0`
disables it. Falls back to the metadata floor on any error.

See [[Configuration]] for the Marker and vision environment variables.
