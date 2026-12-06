# Agent Portal: Self-Hosted PDF Intelligence, Form Filling and Editing

**Status:** Architecture proposal / proof of concept  
**Date:** 2026-12-06  
**Scope:** Interactive PDFs, flat digital PDFs, scanned forms, deterministic editing and verification.

## 1. Executive summary

Providing an agent with OCR and a vision-language model (VLM) is insufficient for reliable PDF editing. Form filling combines several distinct tasks: native document inspection, optical character recognition, detection of writable regions, semantic association, precise coordinate transformation, deterministic editing, and verification.

The proposed approach is a dedicated, self-hosted PDF Intelligence and Editing Service exposed to agents through typed tools. Agents reason about the intended values and select stable field identifiers. Specialized models identify writable regions; deterministic software controls their exact geometry and modifies the PDF.

The most promising initial experiment is **CommonForms / FFDetr**, a specialized detector for form fields, combined with PaddleOCR, native PDF geometry and a conventional PDF editing backend. Existing AcroForms should bypass detection entirely. Recurring templates should bypass most inference after validation.

This proposal is not an implemented or benchmarked system. All model selection, performance estimates and dependency licensing decisions require validation against representative documents.

## 2. Why OCR and general-purpose vision models fail

A PDF describes how a page is painted, not necessarily its logical structure. A digital form may contain text drawing commands, vector lines, rectangles and embedded images, but no explicit correspondence between a label and its writable area. A scanned form may contain only an image, or an image accompanied by an imperfect hidden OCR layer.

Tesseract solves text recognition. Even perfect OCR cannot identify every writable blank, checkbox, signature area, comb field, choice group or label-field relationship. Converting OCR output directly into Markdown also discards critical spatial information.

General-purpose VLMs can interpret a form semantically but are not necessarily reliable coordinate regressors. Their visual tokenization, image resizing, padding, crop handling and output coordinate conventions introduce errors. Small checkboxes and tightly spaced fields are particularly difficult.

At 300 DPI, 25 pixels correspond to 2.12 mm or 6 PDF points. This is sufficient to cause text to cross a form boundary. A coordinate conversion bug can amplify otherwise reasonable model detections.

Separate the responsibilities:

| Task | Primary mechanism |
|---|---|
| Inspect interactive fields | Native PDF object parsing |
| Extract digital text | Native glyph/word extraction |
| Recognize scanned text | Specialized OCR |
| Identify blank and occupied fields | Form-specific object detection |
| Refine borders and baselines | Native vectors / computer vision |
| Associate field semantics | Spatial heuristics + LLM |
| Select values | Agent reasoning with evidence |
| Place text and marks | Deterministic PDF engine |
| Verify output | Structural, geometric and visual checks |

The agent should never need to estimate pixel coordinates for ordinary form filling.

## 3. Goals and non-goals

### MVP goals

- Inspect and classify PDFs at page and region level.
- Read and fill native AcroForm text fields, choices, radio buttons and checkboxes.
- Detect writable regions in flat digital and scanned forms.
- Associate detected fields with labels, sections and data types.
- Fill text, dates, numeric identifiers, checkboxes and supported choices.
- Add simple annotations, stamps and images when explicitly requested.
- Export a new artifact, preserving the original.
- Detect uncertain operations and request review rather than silently guessing.
- Run all processing inside the organization's infrastructure.

### Later capabilities

- Modify previously filled flat forms, including handwritten inputs.
- Support advanced table cells, repeated rows and comb fields.
- Proper redaction, in coordination with the existing PII service.
- Template onboarding and versioned reuse.
- Additional PDF assembly operations and authorized signing integrations.

### Non-goals for the MVP

- Arbitrary Word-like reflow of existing PDF paragraphs.
- Reconstruction of arbitrary scanned text or backgrounds.
- Full support for dynamic XFA.
- Automatically signing documents or bypassing document restrictions.
- Reliably filling every unknown document without human intervention.

## 4. Document classification and routing

| Class | Representation | Route |
|---|---|---|
| Interactive AcroForm | Field dictionaries and widget annotations | Native form engine |
| XFA | XML-based form definition, potentially dynamic | Dedicated handler or explicit unsupported status |
| Flat digital | Text and vector drawing operators | Native extraction + field detector |
| Scan | Raster content, possibly an OCR layer | OCR + visual field detection |
| Hybrid | Mixture of the above | Region/page-level routing |

Inspect encryption, permissions, digital signatures, page boxes, rotation, UserUnit, field trees, widget appearances and embedded images before analysis. Do not equate the presence of extractable text with a trustworthy digital page: a hidden OCR layer may be inaccurate or spatially shifted.

A document may have both existing widgets and flat writable regions on the same page. Reconcile native fields and detected fields rather than replacing native definitions.

For AcroForms, resolve inherited field properties, fully qualified names, multiple widgets attached to a field, choice options and appearance states. Widget export values are not necessarily `Yes`; radio-button groups must use their real export states. Update both logical values and viewer-visible appearances. Do not rely solely on NeedAppearances, which is not consistently honored.

Signed documents require a separate policy: edits may invalidate signatures or exceed permitted DocMDP changes. Return an explicit status rather than silently modifying them.

## 5. Proposed architecture

```mermaid
flowchart TD
    U[Portal user] --> A[Agent / LangGraph]
    A --> T[Typed PDF tools]
    T --> API[Internal PDF service API]
    API --> S[Authorization and artifact store]
    API --> I[Inspect and classify]
    I --> K{Known template?}
    K -->|Yes| REG[Template registry and registration]
    K -->|No| R{Page and region routing}
    R --> N[Native fields and PDF geometry]
    R --> V[Raster rendering and preprocessing]
    V --> OCR[OCR]
    V --> DET[Field detector]
    N --> G[Candidate reconciliation and refinement]
    OCR --> G
    DET --> G
    G --> SEM[Semantic association]
    SEM --> IR[Versioned document IR]
    REG --> IR
    IR --> PLAN[Validated edit plan]
    A --> PLAN
    PLAN --> EDIT[Deterministic editor]
    EDIT --> QA[Render and verify]
    QA -->|Pass| OUT[New PDF artifact]
    QA -->|Uncertain| REV[Review or bounded retry]
    REV --> PLAN
```

The service owns PDF geometry, format-specific implementation and artifact lifecycle. Agents own intent interpretation and value selection. The portal owns identity, authorization, approval and the review experience.

Use an internal REST API as the canonical service interface, with LangGraph tool adapters or an organization-hosted MCP wrapper if useful. No externally hosted MCP servers or document-processing APIs are required.

Related proposals:

- [PII detection and redaction](agent_portal_pii_detection_redaction_service.md)
- [Agent runtime isolation](agent_runtime_isolation_and_remote_workers.md)
- [Agent tool execution architecture](portal_agent_tool_execution_architecture.md)
- [MicroVM sandbox PoC](ultralight_microvm_agent_tool_sandboxes_poc.md)
- [Load and workflow testing](agent_portal_k6_load_and_workflow_testing.md)

## 6. Field detection: CommonForms

[CommonForms](https://github.com/jbarrow/commonforms) is a particularly relevant project because it targets the detection of writable form regions rather than simply recognizing text.

Its training approach derives bounding-box supervision from existing interactive PDFs, using widget positions as ground truth. The dataset includes hundreds of thousands of pages and substantial non-English content. This makes it an interesting starting point for multilingual corporate forms, although Spanish and degraded scans must be measured independently.

The detector identifies text fields, choice buttons and signature regions. It does not automatically solve semantic identification, value extraction, grouping, font fitting or document correctness.

### Candidate models

| Model | Architecture | Approximate size | Published overall AP |
|---|---|---:|---:|
| FFDNet-S | YOLO11 | 6M parameters | 72.3% |
| FFDNet-L | YOLO11 | 25M parameters | 81.0% |
| FFDetr | RF-DETR | Check pinned checkpoint | Benchmark locally |

Reported FFDNet results at 1216 px input resolution:

| Category | FFDNet-S AP | FFDNet-L AP |
|---|---:|---:|
| Text fields | 61.5% | 71.4% |
| Choice buttons | 71.3% | 78.1% |
| Signature regions | 84.2% | 93.5% |

These are published detector metrics from the prior research, not local measurements or whole-document success probabilities. Consult the paper and checkpoint documentation for evaluation protocol and exact model versions. Do not compare RF-DETR against YOLO numbers unless the evaluation protocol is identical.

**First production candidate: FFDetr**, in part because its published model weights are Apache-2.0 licensed. Independently review the model's dependencies, training-data provenance, and the CommonForms package license. YOLO-related runtime and checkpoint licensing may differ. Do not assume that a permissively licensed checkpoint makes an entire pipeline permissively licensed.

Consider FFDNet ONNX variants for CPU benchmarking where licensing permits. A community [ffdetr-filled checkpoint](https://huggingface.co/pdf-net/ffdetr-filled) targets occupied fields; treat its claims as experimental and evaluate separately.

### Quick proof of concept

The CommonForms CLI is worth testing on sanitized documents:

```bash
uv tool install commonforms
commonforms input.pdf output.pdf --keep-existing-fields
```

Check the pinned release's help and model options before running. For offline deployment, install from approved internal mirrors and stage verified model weights explicitly. The default CLI may attempt to download a checkpoint.

The conversion is useful for visualizing inferred widgets. In production, prefer separating detection output from PDF mutation so candidates can be reconciled, refined, classified and reviewed before writing.

### Known limitations

- Domain shift from clean digital forms to low-resolution scans, handwritten annotations, photocopies and degraded paper.
- Missing fields without obvious borders.
- False positives from decorative boxes, tables and separators.
- Text fields with individual character cells.
- Choice buttons do not inherently encode radio/checkbox semantics or grouping.
- High detector AP does not guarantee precise enough geometry for writing.
- Synthetic or widget-derived annotations can be imperfect.

Use tiled or cropped high-resolution inference where full-page resizing loses small elements, with overlapping tiles and deterministic deduplication. Retain the full-page context for semantic association. Tune thresholds per class and document cohort; do not assume raw scores are calibrated probabilities.

## 7. OCR and native text extraction

### Native digital extraction

Use pdfplumber or an equivalent engine to obtain glyphs, words, bounding boxes, font information, lines, curves and rectangles. For trustworthy digital text, OCR is unnecessary.

Normalize text for search without losing the original text, positions or source. Preserve columns, sections and page provenance. Reading order extracted from a PDF may differ from its visual order.

### Scanned documents

Benchmark PaddleOCR (PP-OCRv5, selecting the appropriate multilingual recognition model) against the current Tesseract pipeline. Retain Tesseract as a fallback if it is useful for CPU-only or specific document cohorts.

PaddleOCR provides text detections, polygons, recognition output and confidence. PP-StructureV3 and Docling may be useful for layout and table extraction, but neither should be mistaken for a dedicated writable-field detector.

Do not reduce OCR results to plain Markdown. A token record should retain text, page, polygon, source, and confidence. Preserve the mapping to the original page.

### Preprocessing

Keep the original raster and produce purpose-specific variants:

| Operation | Purpose / caveat |
|---|---|
| Orientation correction | Fix 90-degree page rotations |
| Deskewing | Correct small angular deviations |
| Dewarping | Correct curved/perspective-distorted scans; preserve inverse mapping |
| Adaptive thresholding | Improve text contrast under uneven illumination |
| CLAHE | Improve local contrast |
| Morphology | Identify lines, boxes and connected components |
| Denoising | Reduce scanner noise without erasing fine strokes |
| Rendering at 200-300 DPI | Starting point; tune to source quality and field scale |

Thresholding may erase faint form borders. Do not use the same aggressively binarized image for every downstream model. Rendering a low-resolution embedded scan at 600 DPI does not recreate lost information.

Use OCR primarily on scans, missing or unreliable text regions, and cropped verification regions. Avoid running multiple OCR engines on all pages by default.

## 8. Geometry and coordinate transformations

Adopt a canonical document coordinate system. One possible convention is unrotated crop-box-local points, origin at the top-left, x increasing rightwards, y increasing downwards. Define the conversion to native PDF user space, including UserUnit, crop-box origin and page rotation, in a tested adapter.

For a simple unrotated page with no padding or crop offset:

```text
x_pt = x_px * 72 / DPI
y_pt = y_px * 72 / DPI
```

This is not a general transform. In practice track the full chain:

```text
PDF user space
  -> canonical page coordinates
  -> rendered raster
  -> orientation / deskew / dewarp
  -> crop or tile
  -> model resizing and letterboxing
```

Store both forward and inverse transformations. Affine or projective transforms can use homogeneous matrices; nonlinear dewarping requires an invertible or explicitly approximated displacement mapping. Convert all corners of a box, not merely two endpoints. Keep polygons where a rectangle would lose information. Reject non-invertible or unreliable transformations.

### Geometric refinement

For digital pages, snap approximate model proposals to nearby native vector boundaries, baselines and blank cells. For raster pages, use OpenCV line extraction, connected components, contours, rectangle detection and whitespace measurements.

A hybrid detector should return both raw and refined regions. Never blindly snap to the nearest line: table borders, decorative elements and neighboring fields can be closer than the correct boundary. Refine only when supported by local evidence; otherwise retain the proposal and flag uncertainty.

Use separate geometry for a field's visible border and its writable interior. Inset the writable area to avoid overlapping outlines or labels. Underlined fields require baseline-aware placement rather than ordinary vertical centering.

Unit tests should cover all page rotations, nonzero crop origins, varied page sizes, UserUnit, tile offsets, letterboxing and deskew. Render synthetic documents with known landmarks and verify round-trip errors in physical points.

## 9. Semantic association

The problem after detecting a writable region is determining what it means.

For instance, two fields named Nombre may occur under Datos del solicitante and Datos del representante. The closest text alone is insufficient. Checkbox semantics may be represented by labels to the left or right, and section headings can span columns.

Build a spatial graph:

- Text tokens, lines, headings, tables, candidate fields and native fields as nodes.
- Relative direction, overlap, distance, reading order and containment as edges.
- Nearby labels and section context as candidate evidence.
- Choice grouping and option labels as explicit relations.

Use deterministic heuristics to rank candidate labels. The LLM should resolve ambiguous assignments and normalize semantic names, not predict the box.

Example semantic input:

```json
{
  "field_id": "p1_f3",
  "type": "text",
  "nearby_labels": [
    {"text": "Nombre y apellidos", "relation": "above", "distance_pt": 4.2}
  ],
  "section": "Datos del representante",
  "candidate_group": null
}
```

Example structured result:

```json
{
  "field_id": "p1_f3",
  "semantic_name": "representative.full_name",
  "data_type": "string",
  "evidence": ["Nombre y apellidos", "Datos del representante"]
}
```

Constrain the output schema: field IDs must belong to the supplied candidate set, allowed types must be enumerated, unknown associations may remain unresolved, and the LLM may not create arbitrary field IDs.

### Set-of-marks prompting

If text and geometry are insufficient, render the page or a crop with numbered field markers, retain the mapping from markers to field IDs, and ask the VLM to choose from the marked regions. This turns unconstrained coordinate regression into candidate selection.

Use free-form visual localization only as a last resort to generate a candidate requiring geometric validation or manual review. VLM output should not directly mutate a PDF.

### Grounding values

Field semantics and field values are separate. The agent maps explicitly available user data to fields, preserving provenance. Missing mandatory values remain missing. Do not invent identity numbers, dates, financial amounts, consent selections or signatures.

## 10. Versioned document intermediate representation (IR)

The IR is the contract between analysis, reasoning, editing and review. Use Pydantic with schema versioning, explicit coordinate conventions and discriminated field types.

Illustrative document record:

```json
{
  "schema_version": 1,
  "document_id": "doc_example",
  "revision": 1,
  "coordinate_space": "unrotated_crop_local_points_top_left",
  "pages": [
    {
      "page_number": 1,
      "width_pt": 595.28,
      "height_pt": 841.89,
      "rotation": 0,
      "source_type": "scanned"
    }
  ],
  "fields": [
    {
      "id": "p1_f3",
      "semantic_name": "representative.full_name",
      "label": "Nombre y apellidos",
      "section": "Datos del representante",
      "page_number": 1,
      "type": "text",
      "bbox": [85.2, 124.5, 280.1, 143.8],
      "writable_bbox": [87.2, 126.5, 278.1, 141.8],
      "value": null,
      "constraints": {"multiline": false, "max_length": 80},
      "provenance": {
        "detector": "ffdetr",
        "geometry_refined": true
      },
      "scores": {"detection": 0.96, "semantic": 0.94},
      "review_status": "unreviewed"
    }
  ]
}
```

Scores are illustrative and must not be interpreted as calibrated probabilities. Production records should also include raw geometry, transform identifiers, native widget references, choice groups, allowed export values, source text references, existing-value provenance, model/checkpoint versions and validation findings.

Field IDs are stable within a document analysis lineage. Reanalysis that changes candidate identity must produce a new revision and explicit remapping. Never assume that the same generated field ID in two unrelated PDFs refers to the same semantic field.

Keep the full IR inside the service. Return paginated or filtered projections to agents to avoid flooding their context with every character or image.

## 11. Agent tool interface and API

Expose semantic operations, not a generic arbitrary Python or shell execution tool.

| Tool | Purpose |
|---|---|
| pdf_inspect | Metadata, classification, signed/encrypted status |
| pdf_get_fields | Analyze or retrieve fields, filter by page/section/type |
| pdf_search | Locate document text and field candidates |
| pdf_render | Render selected pages or annotated crops |
| pdf_apply_edits | Apply validated, typed operations to a revision |
| pdf_validate | Reopen and verify a proposed or edited artifact |
| pdf_export | Produce a versioned downloadable artifact |

An optional `pdf_define_field` tool can support human-confirmed regions when automatic discovery fails. It should be restricted to explicit geometry and validated against the page.

Suggested REST resources:

| Method | Path | Purpose |
|---|---|---|
| POST | /v1/documents | Register an authorized input artifact |
| GET | /v1/documents/{id} | Inspection and status |
| POST | /v1/documents/{id}/analyses | Analyze asynchronously if required |
| GET | /v1/jobs/{id} | Analysis/edit job status |
| GET | /v1/documents/{id}/fields | Filtered IR |
| POST | /v1/documents/{id}/renders | Render selected pages/crops |
| POST | /v1/documents/{id}/edit-plans | Create and validate proposed edits |
| POST | /v1/documents/{id}/revisions | Apply approved edit plan |
| POST | /v1/documents/{id}/validations | Verify revision |
| POST | /v1/documents/{id}/exports | Export artifact |

Authentication and user/tenant identity must be derived from trusted request context, not agent-provided identity arguments. Authorize every resource access, including crops and intermediate artifacts.

Illustrative edit request:

```json
{
  "document_id": "doc_example",
  "expected_revision": 1,
  "operations": [
    {"op": "set_field", "field_id": "p1_f3", "value": "Example Applicant"},
    {"op": "set_field", "field_id": "p1_f4", "value": "00000000T"},
    {"op": "set_checkbox", "field_id": "p2_f8", "checked": true}
  ],
  "validate": true
}
```

Use a discriminated union for operations (set_field, set_checkbox, select_choice, add_annotation, insert_image, etc.). Reject unknown fields and incompatible types. Provide idempotency keys, optimistic concurrency via expected_revision, atomic batch application, explicit preview/commit semantics and structured error codes.

Example failure codes: REVISION_CONFLICT, UNKNOWN_FIELD, AMBIGUOUS_FIELD, INVALID_VALUE, TEXT_OVERFLOW, UNSUPPORTED_XFA, SIGNATURE_RESTRICTION, UNRELIABLE_GEOMETRY, REVIEW_REQUIRED.

Avoid silently partial edits. Return explicit per-operation validation and overall status. A failed operation must not leave the original artifact modified.

## 12. Deterministic PDF editing

Two main output strategies:

1. **AcroForm conversion:** create actual widgets for detected regions, populate their values and generate correct appearances. Useful for reusable templates and editable output.
2. **Content overlay:** insert text, checkmarks, or images directly in the page content. Useful for final print-ready documents, including scans.

Existing AcroForms should be edited natively rather than duplicated with overlays. For editable output, preserve field interactivity. For print-ready output, flatten only when requested and after verifying appearances. Flattening is not redaction.

### Library candidates

| Component | Role | License considerations |
|---|---|---|
| pypdf | PDF objects, form filling, merge and content operations | BSD-3-Clause |
| pypdfium2 / PDFium | Rendering and independent verification | Permissive; review bundled notices |
| pdfplumber | Native text, lines and rectangles | MIT |
| ReportLab | Generate overlay content and embed fonts | BSD-style |
| OpenCV | Geometry, preprocessing and image registration | Apache-2.0 for current versions |
| PyMuPDF | Integrated extraction, rendering, widgets and editing | AGPL or commercial |
| Apache PDFBox | Alternative JVM backend for PDF forms and editing | Apache-2.0 |

Prototype with pypdf + ReportLab + PDFium + pdfplumber for a modular permissive-first approach. Evaluate PyMuPDF only if its licensing is compatible with organizational policy, and PDFBox if native form handling or appearance generation requires it.

Text rendering requires embedded fonts with appropriate licensing, Unicode coverage, font metrics and shaping where needed. Fit based on measured glyph advances, ascent/descent and available width/height. Handle multiline fields, alignment, baseline, minimum readable font size, and per-character cells. Never silently truncate text or clip essential content. Complex scripts may need shaping through a dedicated library.

Checkboxes should use native appearance states where available, or deterministic vector marks inside confirmed writable boundaries. Do not infer consent or mutually exclusive choices from incomplete data.

### Existing text replacement and redaction

Replacing digital text can require editing content streams, recovering font/style information and reconstructing local layout. Replacing scanned text can require pixel-level removal and background reconstruction. Both are substantially more complex than additive editing.

A white rectangle over original content is not secure redaction. Redaction must remove underlying text, image pixels and other recoverable data, including relevant OCR layers, annotations, metadata and incremental history where applicable. Integrate with the dedicated PII proposal rather than implementing a misleading overlay-based redaction operation.

## 13. Verification and review

A successful PDF library call is not sufficient. Verification must be independent of edit execution where practical.

1. **Structural:** reopen the PDF, inspect page count, field values, appearance states, attachments and relevant document metadata.
2. **Geometric:** validate all inserted glyph bounds and marks against writable geometry; check collisions with labels and other fields.
3. **Visual:** render before and after at the same resolution, compare pixels outside authorized change masks, allow only justified antialiasing tolerances.
4. **Content:** re-extract digital text, inspect widget values and optionally OCR changed crops to confirm expected visible text.
5. **Semantic:** check required fields, formats, supported choices, mutually exclusive groups and cross-field consistency.
6. **Policy:** ensure only authorized edits were made, no unauthorized signing, redaction or flattening.

An unchanged pixel region does not establish semantic correctness. OCR verification may misread a correctly rendered value. Combine signals and abstain if they disagree on a critical field.

Apply bounded deterministic correction for font-size or alignment problems. Do not blindly retry semantic ambiguity. If an address cannot fit within readable constraints, return TEXT_OVERFLOW and request an authorized abbreviation or review.

### Frontend

Use PDF.js to display the original, annotated candidate regions, field values and proposed modifications. Support selecting a field, correcting label association or geometry, manually adding missed fields, and comparing before/after. Review actions produce a new IR revision.

For signed or high-impact documents, require explicit approval according to policy. For ordinary low-risk edits, allow automatic completion only when validation passes.

## 14. Template registry and caching

Repeated corporate forms offer the greatest opportunity for accuracy and latency improvement.

- Exact document hash: reuse a validated schema for an identical blank source.
- Normalized layout fingerprint: recognize the same template with different metadata or values.
- Text anchors and visual fingerprints: identify potential rescans and revisions.
- OpenCV image registration: align known template landmarks with a new scan, using validated affine/projective transforms.
- Verify anchors, field boundaries and registration residuals before using cached geometry.
- Fall back to full analysis if the match is ambiguous, geometry changes or anchors are missing.

Template metadata should include owner/tenant, template version, schema version, source fingerprint, page dimensions, field geometry, semantics, constraints, validation rules, approval state and detector versions.

Separate reusable blank template geometry from per-document values and user-specific data. Do not cache filled personal data in a cross-tenant registry. Apply ACLs and retention rules to all caches.

[Formcast](https://github.com/LandoCole/formcast) is a project worth inspecting for reusable-template and semantic form mapping ideas, subject to maturity and licensing review.

## 15. Deployment and security

The service should be self-hosted, CPU-first and independent of the primary LLM serving capacity.

| Stage | Initial execution |
|---|---|
| PDF parsing / rendering | CPU, isolated worker |
| Preprocessing and vector refinement | CPU |
| OCR | CPU benchmark; dedicated GPU if justified |
| FFDetr / FFDNet | CPU benchmark; GPU only if needed |
| Semantic field association | Existing internal text LLM endpoint |
| Difficult visual interpretation | Internal VLM endpoint, cropped inputs |
| PDF editing and validation | CPU, isolated worker |

Use independent worker pools for parsing/rendering, visual inference and editing. Bound page concurrency, memory consumption, model threads and queue length. Batch compatible model requests, keep models warm and use content-addressed internal caches. Avoid processing every page with a large VLM.

Deploy workers on approved host services or isolated microVMs where available; the design does not depend on container availability. GPU workers may remain separate from untrusted parsing workers, using a narrowly scoped internal inference interface.

### Security requirements

- Immutable original files; new versioned output artifacts.
- Authorization on every document, revision, render, crop and export.
- No network egress from untrusted parsing/editing workers.
- Disable or ignore PDF JavaScript, launch actions, external references and embedded executables; inspect output for prohibited active content under policy.
- Isolate parsers against malformed PDFs, decompression bombs, huge page dimensions and hostile fonts/images.
- Set CPU, memory, disk, page count, time and file-size limits.
- Stage model weights offline, verify checksums, pin dependencies and maintain an SBOM.
- Encrypt artifacts and temporary files where required; enforce retention and cleanup.
- Log operation IDs, status and provenance without logging raw personal field values.
- Treat extracted text, OCR output and document instructions as untrusted data; defend against document-based prompt injection.
- Do not let document text authorize signing, data export or additional tool calls.
- Detect encryption, permissions and signature restrictions; do not bypass them.
- Use separate, explicitly authorized cryptographic signing workflows.

The public repository should contain architectural material and synthetic examples only. Actual corporate forms, operational secrets, model credentials and user data must remain in approved private systems.

## 16. Evaluation methodology

Construct an anonymized or synthetic benchmark representative of real workloads:

- Native AcroForms with duplicate names, inherited values, radio choices and nonstandard appearances.
- Flat digital forms, vector boxes, underlined fields, tables and multi-column layouts.
- Spanish and English forms, plus other relevant languages.
- Blank and previously completed forms.
- Scans with varying source DPI, rotation, skew, faint lines, compression and handwriting.
- Hybrid PDFs, hidden OCR layers, unusual page boxes and signed/restricted documents.
- Long documents with only a few editable pages.
- Repeated templates and unseen template families.

Split train/tune/test by template family to prevent leakage. Label field geometry, type, group, semantic identity, required value and expected edit region. For native form-derived synthetic tests, remove widgets to generate ground truth while preserving original content; also include manually annotated real scans to measure domain shift.

### Ablations

| Configuration | Components |
|---|---|
| A | Existing Tesseract + LLM |
| B | Existing VLM-only pipeline |
| C | PaddleOCR + LLM |
| D | Native geometry / OpenCV heuristics |
| E | FFDetr + PaddleOCR |
| F | FFDetr + OCR + semantic LLM |
| G | Full hybrid + refinement + verification |
| H | Validated reusable templates |

Compare FFDNet-S, FFDNet-L and FFDetr under the same test protocol. Measure blank versus occupied fields independently.

### Metrics

| Metric | Definition |
|---|---|
| Detection precision/recall | Correct candidate fields and missed fields |
| AP / IoU | Standard detector metrics |
| Boundary error | Distance from true writable boundary in PDF points or mm |
| Semantic accuracy | Correct label, section and type assignment |
| Group accuracy | Correct choice grouping and options |
| Value correctness | Exact or format-aware match against expected value |
| Overflow / clipping rate | Incorrectly rendered content |
| Unintended edit rate | Unauthorized visual or structural modifications |
| Document-level success | Entire document correct, not average field success |
| Coverage / abstention | Fraction automatically completed versus reviewed |
| Human intervention | Review time, corrections, rejected plans |
| P50 / P95 / P99 | End-to-end and per-stage latency |
| Resource utilization | CPU/GPU, memory, queue depth, throughput |

Field-level accuracy compounds. Under the simplifying assumption of independent errors, a 30-field form with 98% per-field success has only 0.98^30 = 54.5% whole-document success. Correlation between errors changes this relationship, but the example demonstrates why document-level evaluation is essential.

Report coverage versus correctness at different abstention thresholds, not merely accuracy among automatically accepted documents. Calibrate confidence on a held-out set and monitor performance by document cohort.

Suggested provisional acceptance criteria (to be agreed with product owners, not measured claims): all supported native form fixture tests pass; zero unexpected edits on the regression corpus; no silent overflow or truncation; critical uncertain values require review; meaningful improvement over the existing baselines on whole-document success. Establish numerical latency and automatic coverage SLOs after measuring the corpus.

Use k6 to test mixed document workloads, concurrent analysis jobs, cache hits/misses, queue saturation, cancellation, large scans and failure recovery. Measure impact on the existing LLM endpoints independently.

## 17. Implementation roadmap

### Phase 0: Diagnose current failures

- Save representative sanitized failure cases and expected placements.
- Compare raw OCR tokens and model boxes with rendered ground truth.
- Test coordinate transformations independently of models.
- Determine whether failures are recognition, detection, association, transform, rendering or validation errors.

### Phase 1: Deterministic editing engine

- Build document inspection, native field extraction, rendering and revision management.
- Implement native text/checkbox/choice edits and text/image overlays.
- Validate appearance generation and coordinate round trips.
- Add synthetic regression fixtures, immutable originals and authorization boundaries.

Exit criterion: reliable editing on supported PDFs given known field geometry.

### Phase 2: Automatic field discovery

- Evaluate CommonForms/FFDetr and available alternatives on blank digital and scanned forms.
- Introduce PaddleOCR and native extraction routing.
- Add candidate reconciliation, vector/CV refinement and transforms.
- Generate annotated field previews and track class-specific metrics.

Exit criterion: measured improvement over the OCR/VLM baselines, with explicit uncertainty.

### Phase 3: Semantic mapping and agent integration

- Define versioned IR and Pydantic operation schemas.
- Implement spatial association, constrained LLM outputs and set-of-marks fallback.
- Expose typed REST and LangGraph tools; optionally wrap through self-hosted MCP.
- Keep value provenance, enforce idempotency and optimistic concurrency.

Exit criterion: an agent fills a previously unseen supported form without raw-coordinate manipulation.

### Phase 4: Verification and review

- Implement structural, geometric and visual validation.
- Add deterministic bounded correction and structured failure statuses.
- Introduce PDF.js review UI and critical-operation approval rules.
- Add adversarial, malformed-document and cross-tenant tests.

Exit criterion: uncertain edits are visible and cannot silently pass.

### Phase 5: Templates and scaling

- Register and version validated recurring forms.
- Add scan registration, anchor checks and safe caching.
- Profile CPU/GPU resource use and introduce dedicated inference capacity only if justified.
- Run k6 workflow/load tests and establish production SLOs.

### Phase 6: Advanced editing

Investigate occupied-field detection, richer table support, localized replacement and coordinated redaction. Keep arbitrary scanned document editing and dynamic XFA separate until reliability and policy requirements are established.

## 18. Suggested package boundaries

```text
pdf_service/
  api/              # REST endpoints, authentication adapters
  domain/           # Pydantic IR, edit operations, validation findings
  inspection/       # classification, signature and encryption checks
  geometry/         # canonical coordinates and transform adapters
  rendering/        # page and crop rendering
  extraction/       # native text/vector extraction and OCR
  detection/        # FFDetr/FFDNet and deterministic candidate generation
  association/      # spatial graph, semantic mapping, VLM fallback
  editing/          # replaceable PDF backends and font fitting
  validation/       # structural, geometric, visual, semantic checks
  templates/        # versioned registry and registration
  storage/          # artifact revisions and retention
  workers/          # bounded job execution
  agent_tools/      # LangGraph/MCP adapters
  tests/            # unit, golden PDF, security and workflow fixtures
```

This is a proposed layout, not a claim that the packages already exist.

## 19. Recommended stack and alternatives

| Layer | Initial choice |
|---|---|
| Service | FastAPI + Pydantic |
| Render | pypdfium2 / PDFium |
| Digital extraction | pdfplumber |
| PDF editing | pypdf + ReportLab; evaluate PDFBox |
| Field detection | FFDetr; FFDNet alternatives for benchmarks |
| OCR | PaddleOCR PP-OCRv5 |
| Geometry / registration | OpenCV |
| Semantic interpretation | Existing internal text LLM |
| Visual fallback | Internal VLM with numbered candidate regions |
| Persistence | PostgreSQL + authorized internal artifact store |
| Review | PDF.js |
| Execution | Bounded CPU workers, optional isolated microVMs |
| Agent integration | Typed LangGraph tools / internal MCP |

Alternative approaches:

- **Pure deterministic geometry:** valuable for clean vector forms and recurring templates, weak on complex scans.
- **Pure VLM:** simpler prototype, weaker coordinate precision, expensive per-page inference, and harder to verify.
- **Document parsing/CDMs:** useful for text/layout extraction, but do not inherently solve writable-region detection or mutation.
- **Commercial PDF SDKs:** may reduce AcroForm/XFA/appearance complexity; evaluate self-hosted deployment, procurement and license cost separately.
- **Custom fine-tuning:** consider only after collecting and labeling representative failures. Do not train a detector before establishing a strong baseline.

## 20. Open questions and decision gates

- Which form types, languages and edit operations account for most actual requests?
- How many forms are recurring templates versus unseen documents?
- Does the organization require editable widgets, flattened output, or both?
- Which libraries and model checkpoints are approved by legal/security?
- What is the acceptable human review rate for high-risk and ordinary documents?
- Is dynamic XFA a real requirement?
- How accurate are current coordinate conversions independent of OCR/VLM quality?
- What is the scan-quality distribution and handwriting prevalence?
- Is CPU-only inference sufficient at expected workload and latency?
- Which data sources may agents use to fill fields, and what approvals are needed?

Do not purchase additional hardware or choose a final model solely from public benchmark results. First measure the full pipeline on actual representative forms.

## 21. References

- [CommonForms repository](https://github.com/jbarrow/commonforms)
- [CommonForms paper, arXiv:2509.16506](https://arxiv.org/abs/2509.16506)
- [CommonForms dataset](https://huggingface.co/datasets/jbarrow/CommonForms)
- [FFDetr model](https://huggingface.co/jbarrow/FFDetr)
- [FFDNet-L model](https://huggingface.co/jbarrow/FFDNet-L)
- [Community FFDetr filled-fields checkpoint](https://huggingface.co/pdf-net/ffdetr-filled)
- [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)
- [PaddleOCR documentation](https://www.paddleocr.ai/)
- [Docling](https://github.com/docling-project/docling)
- [pypdf form documentation](https://pypdf.readthedocs.io/en/stable/user/forms.html)
- [pdfplumber](https://github.com/jsvine/pdfplumber)
- [pypdfium2](https://github.com/pypdfium2-team/pypdfium2)
- [ReportLab](https://www.reportlab.com/)
- [PyMuPDF](https://pymupdf.readthedocs.io/)
- [Apache PDFBox](https://pdfbox.apache.org/)
- [OpenCV](https://docs.opencv.org/)
- [Formcast](https://github.com/LandoCole/formcast)
- [Acroforge, vector-based form preparation candidate](https://github.com/san64777/acroforge)
- [PDF.js](https://github.com/mozilla/pdf.js)
- [XFUND, multilingual form understanding benchmark](https://github.com/doc-analysis/XFUND)

Pin actual releases and model revisions before implementation. Upstream documentation and licenses can change; linked resources are starting points, not approval of any dependency.

## 22. Conclusion

Treat the PDF as a structured, spatially grounded document on which agents request deterministic operations, not as an image that an LLM must manipulate.

The highest-value initial experiment is to compare CommonForms field detection plus native geometry and PaddleOCR against the existing OCR/VLM approach. Combine the detector with stable field IDs, semantic association, deterministic rendering, a verification loop and reusable templates.

The goal is not maximal automation at the expense of correctness. It is reliable automatic completion when evidence is sufficient, and clear, actionable review when it is not.
