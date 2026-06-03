# Extraction

`qpedia-extract` dispatches by MIME type over a registry of extractors.
Each extractor turns raw bytes into plain text (or Markdown) for the
classify and distill stages.

## Format coverage

| Format | Strategy |
|---|---|
| Plain text / Markdown / JSON / XML | Passthrough |
| PDF (text layer) | **pdfium** — fast, lossless direct extraction |
| PDF (scanned / image-only) | Delegated to the Marker sidecar; falls back to the sparse pdfium result if Marker is unavailable |
| DOCX / PPTX / ODT / RTF / EPUB | pandoc subprocess |
| HTML | Readability pass (`scraper`) selects the main content container, then pandoc → GFM Markdown |
| Images | Metadata floor (dimensions, filename, MIME); optional OCR + vision description when a vision-capable LLM is configured |
| Archives (zip) | Expanded into a locked folder, one child source + job per entry (with zip-slip / zip-bomb guards) |
| Audio / video | Metadata floor (format, size, duration/tags); transcription sidecar planned |

Anything with no registered extractor degrades to a terminal `tainted`
state with a `source.unsupported` audit note — re-drivable once an
extractor for its type lands. It is never silently dropped.

## PDF: pdfium is the engine

PDF extraction is built on **pdfium** — Chrome's PDF library — via the
`pdfium-render` Rust crate (`crates/qpedia-extract/src/pdf.rs`). pdfium is
the primary extractor for *every* PDF and the universal fallback; the
Marker sidecar is an optional OCR layer on top, never a replacement.

### Runtime library

pdfium is a native dynamic library loaded at runtime. The loader searches,
in order:

1. `$QPEDIA_PDFIUM_DIR`
2. the directory of the running binary
3. `./vendor/pdfium`
4. `./pdfium`
5. the system library path

The repo ships `scripts/fetch-pdfium.sh` to vendor the prebuilt binary,
and the deployment image downloads it from the `pdfium-binaries` releases
at build time.

### Two-pass strategy

`PdfExtractor`:

1. **Phase 1 — pdfium text layer.** Loads the document and extracts the
   text layer page by page (fast, lossless), recording page-break offsets.
2. **Phase 2 — OCR fallback.** If the average characters per page is below
   `MIN_CHARS_PER_PAGE` (20), the PDF is treated as scanned/image-only and
   delegated to the **Marker sidecar** (`QPEDIA_MARKER_URL`) for OCR.

`MarkerExtractor` only calls the remote sidecar and returns an error on
failure — it does **not** embed a `PdfExtractor` fallback (that would
create construction-time recursion). `PdfExtractor` owns the fallback: if
Marker fails or is unset, it returns the pdfium phase-1 result (sparse but
not empty), with a warning note.

### Marker-preferred mode

Set `QPEDIA_MARKER_PREFER=1` (with `QPEDIA_MARKER_URL` configured) to route
**every** PDF through Marker first for high-fidelity Markdown (table-heavy
/ multi-column / formula-heavy PDFs). pdfium remains the fallback on any
sidecar error, so a Marker outage never blocks ingestion. If
`QPEDIA_MARKER_PREFER` is set but no URL is configured, the engine logs a
warning and uses pdfium only.

## Image OCR + vision

For a text image (scan / screenshot) a vision-capable LLM transcribes the
text; for pictorial content it describes the image, and that becomes the
page content (metadata kept as a trailer). Auto-enables for vision-capable
providers; `QPEDIA_VISION_MODEL` overrides the model and `QPEDIA_VISION=0`
disables it. Falls back to the metadata floor on any error.

See [[Models]] for the embedding and LLM provider options, and
[[Configuration]] for the Marker and vision environment variables.
