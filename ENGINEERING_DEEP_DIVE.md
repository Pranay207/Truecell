# Inside Truecell: From Documents to Reviewed Spreadsheets

> Engineering Deep Dive · Truecell 2.0

Truecell turns digital PDFs, scans and photographs into spreadsheet data with
an inspectable source trail. Its central engineering challenge is keeping
**what the document says**, **how the extractor read it**, **what validation
questioned** and **what a reviewer changed** distinct throughout the workflow.

[Back to README](README.md) · [Implementation map](docs/IMPLEMENTATION_STATUS.md) ·
[Verification evidence](reports/BUILD_VERIFICATION.md)

## The Problem

A spreadsheet can look clean while containing a shifted column, a dropped
continuation row or an OCR digit error. Conversely, a faithful extraction can
contain a wrong total because the source document itself is wrong.

Truecell therefore has two separate jobs: reconstruct the document faithfully
and expose reasons to question the result. A candidate must not win simply
because it discarded a troublesome total or made the arithmetic look cleaner.
The user needs the original reading, source location, competing evidence and
a clear distinction between a proposed correction and a saved edit.

A cell with no precise source box must also remain visible. Truecell accounts
for every non-empty header and data cell as either located or explicitly
unlocated with a reason; it does not turn missing evidence into confidence.

## The User Experience

The React workspace brings the source document, extracted grid and validation
into one local application served by FastAPI.

- **Upload and profile** accepts supported PDFs and images, then shows page
  quality, routing and extraction progress.
- **Inspect and search** filters across extracted columns while retaining the
  original row identity for source inspection and edits.
- **Review exceptions** collects findings, unlocated values and uncertain OCR
  into a complete paginated queue, with individual checked/reopened states.
- **Preview a correction** shows its effect on findings and equations without
  changing the saved result. Applying an edit requires a reason.
- **Export and recover** produces Draft or Reviewed Excel, CSV and audit JSON,
  and restores saved workspaces after restart.

Processing completion and review completion are separate. A finished extraction
can still need review; a document with failed pages can retain useful partial
data while remaining eligible for recovery.

## From Input to Reviewed Output

```mermaid
flowchart TD
    Input["PDF or image"] --> Profile["Validate input and profile each page"]
    Profile --> Native["Native lines, text and word strategies"]
    Profile --> OCR["Render, deskew and local OCR"]
    Native --> Rank["Rank candidates and retain disagreements"]
    OCR --> Rank
    Rank --> Tables["Reconstruct tables and join continuations"]
    Tables --> Checks["Infer column roles and validate relationships"]
    Checks --> Review["Inspect source, preview and review edits"]
    Review --> Export["Draft or Reviewed Excel, CSV and audit JSON"]
    Rank --> Audit["Page attempts and cell evidence"]
    Audit --> Review
    Rank --> Resume["Verified completed-page checkpoints"]
```

The Python pipeline returns serializable tables, cell sources, page attempts,
findings, inferred constraints and unapplied proposals. The CLI and FastAPI
application use the same conversion engine. A prebuilt React interface lets
source and portable users run the application without Node.js at runtime.

### Route and Rank Using Evidence

Each page is profiled for native text, image coverage, text-layer health,
detected scripts, blur, contrast, skew, rotation, perspective risk and table
likelihood. A useful native text layer can remain a candidate even when the
profile recommends an independent OCR check.

Native extraction begins with ruled geometry and can try text and word-based
reconstruction. OCR uses bundled RapidOCR or installed Tesseract language packs,
with conditional deskew, threshold, perspective and rotation recovery.
Unavailable language packs are reported instead of downloaded or silently
treated as supported. Transformed OCR boxes are mapped back to page coordinates.

Candidate ranking combines layout evidence, retained content, header quality
and structural risks. Trusted native grids receive priority; empty output cannot
beat useful data, and splitting a word into extra columns must not inflate
coverage. Arithmetic errors in the source are not treated as extraction defects
in this ranking.

Every attempted strategy records its result, timing, error and selection reason.
Compatible grids can retain alternative cell readings; incompatible results
produce a disagreement finding. Independent candidates can run with at most two
workers, while dependent recovery remains sequential and ties follow declared
plan order. This bounds concurrency without claiming a measured speedup.

### Reconstruct Tables Without Losing Their Sources

Table reconstruction handles ruled geometry, borderless alignment, wrapped
values, empty columns and source-backed header paths. Full-width titles remain
document context instead of being prepended to every header. Explicit ruled
spans can support grouped labels; ambiguous unruled inheritance stays a review
case rather than being filled automatically.

Continuation joins require adjacent pages, matching column counts, compatible
horizontal spans and compatible headers. A unique match is required. Repeated
headers can contribute to a flagged, source-backed consensus reading, while
business rows are retained without automatic deduplication.

A split record keeps provenance from both pages and retains the lower relevant
OCR score. Each assembled table carries a join receipt: contributing pages,
source-row counts, repeated headers removed and split rows recovered. These
receipts appear in the interface and workbook rather than disappearing into
the final grid.

### Validation Proposes; Review Changes the Data

Column roles such as identifier, phone, date, quantity, amount and balance guide
structural and numeric checks. Decimal arithmetic tests totals, products and
running balances. Relationship discovery requires varied supporting rows and
majority agreement; sparse tables may provide no usable relation.

In the bank demonstration, a printed balance of **1081.00** has a proposal of
**1064.00** supported by adjacent balance equations. Preview evaluates the edit
on a disposable copy and reports its effect without saving. The original
reading remains available whether the user accepts the source as printed or
explicitly records a correction.

Edits preserve before/after values, reasons, timestamps and chained hashes,
then recompute validation and invalidate prior review. The initial extraction
remains an immutable baseline in the workspace. The frontend binds review and
edit requests to the displayed snapshot, and saved review status fingerprints
the source, values, evidence, findings and correction history.

Reviewed Excel requires every current priority item to be individually checked,
an explicit source-check attestation and a current, consistent review snapshot.
This records human review, not independently measured accuracy or authenticated
reviewer identity. Hashes detect inconsistent local state; they are not digital
signatures.

### Recovery Is Bound to the Actual Extraction

A failed engine does not prevent other viable candidates from running, and a
failed page is logged while later pages continue. Completed-page checkpoints
bind to source bytes, extraction code, options, installed OCR packages, runtime
details and model assets. Their payload digests must also match. Changed or
corrupt checkpoints are recomputed; failed pages are not cached as complete.

Workspaces persist source copies, the baseline, current results and review
history using atomic JSON replacement. Loading verifies payload integrity and
the source hash before trusting saved evidence. Untouched partial work can
resume; reprocessing an edited or reviewed result creates a new workspace so
the user's existing corrections are preserved.

## Decisions That Shape the System

| Decision | Engineering reason | Trade-off |
| --- | --- | --- |
| Page-specific routing and multiple candidates | Native pages and scans need different strategies; uncertain text layers benefit from cross-checking | Extra candidates add CPU work and can share the same mistake |
| Rank extraction separately from arithmetic correctness | Preserves printed source errors instead of rewarding lost rows or invented values | A faithful output can still contain validation findings |
| Explicit evidence states for every non-empty cell | Makes exact locations and missing cell boxes inspectable | Page-only evidence still requires manual source inspection |
| Conservative joins, spans and typing | Protects row identity, leading zeros and ambiguous values | Some layouts remain separate or retain text until reviewed |
| Preview, immutable baseline and fingerprint-bound review | Makes corrections inspectable and prevents old review from silently applying to changed data | Edits require renewed review of the resulting snapshot |
| Source/runtime-bound checkpoints | Reuses only completed work from the matching extraction environment | Code, engine or model changes can require recomputation |
| Local OCR and persistent workspaces | Supports offline conversion after installation and restart recovery | Models add distribution size; local files are not encrypted |
| Separate Draft and Reviewed exports | Allows working data to be downloaded while enforcing an explicit review gate | Reviewed status is an attestation, not a correctness guarantee |

## What Failed and What Changed

The [QA report](reports/QA_REPORT.md) records concrete failures and the resulting
behavior. These are development observations, with regressions for the affected
mechanisms.

| Observed failure | Change and evidence |
| --- | --- |
| A primary OCR exception stopped recovery before another engine could run | Isolated attempts, retained error messages and continued recovery; failed pages stay out of completed checkpoints. See [input and recovery tests](tests/test_inputs_recovery.py). |
| Removing blank/footer rows shifted OCR confidence and original readings | Retained rows now carry their actual source records; split joins retain low-confidence continuation evidence. See [OCR tests](tests/test_ocr.py) and [table tests](tests/test_tables.py). |
| A comparison box could make an unsupported current reading appear located | Evidence accounting excludes comparison-only records when locating the working value. See [evidence and review tests](tests/test_evidence_review.py). |
| Review controls could carry across documents, and reprocessing could overwrite reviewed work | Bound requests to the current snapshot and fork edited/reviewed workspaces on re-extraction. See [API regressions](tests/test_api.py). |
| No-table or partial results hid useful audit/download information or recovery | Preserve page errors, downloads and resumable partial states; completion does not imply reviewed quality. See [workspace QA](tests/test_workspace_qa.py). |
| Full-width titles, damaged headers and page continuations distorted structure | Separate title context, retain cited header consensus and expose join receipts. See [semantic validation](tests/test_semantics_validation.py) and the [13-page fixture](reports/THIRTEEN_PAGE_EQUIVALENT.md). |
| XML controls, oversized strings and tiny decimals broke or silently degraded Excel output | Reversible text escaping, numbered Long Text chunks and conservative numeric export preserve the values. See [export edge cases](tests/test_export_edge_cases.py). |

Excel export also uses explicit string types for source text beginning with
formula syntax. Identifiers and leading zeros stay text; only unambiguous
numbers and dates are typed. The workbook includes cell evidence, findings,
provenance, join receipts, constraints, proposals and correction history so the
download remains reviewable outside the application.

## Recorded Outcomes

These results come from the release verification recorded on **October 22,
2026**, principally on Windows with Python 3.11.9. They were not rerun for this
document.

| Check | Recorded result | Interpretation |
| --- | --- | --- |
| Python tests and quality checks | 304 tests passed; Ruff and dependency consistency checks passed | Regression coverage, separate from document accuracy |
| Frontend checks | 16 tests passed, followed by TypeScript and production build checks | API/display coverage; no fresh live browser screenshot pass was recorded in that release audit |
| Development extraction suite | 23/23 source-bound cases passed exact truth checks | Generated known fixtures, including a no-table control; not unseen-document accuracy |
| Saved output integrity | All 23 workbooks matched their frozen audits | Cell values, data types and number formats were verified across 46 audit/XLSX artifacts |
| Bundled OCR isolation | 5/5 scan fixtures passed with external Tesseract excluded | Selected RapidOCR inventory, blur/noise, skew, perspective and sideways cases |
| Scale and complex layout | 50 pages / 800 rows / 12 columns; a separate 13-page / 4-table / 1,092-cell equivalent matched exactly | Disclosed development fixtures; the equivalent is synthetic, not an organizer-supplied or blind document |
| Public-source regression | 126/126 cells and 14/14 flattened headers across two complete Unicode tables | Known public inputs; the separate census audit checked only its declared subset |
| Delivery smoke checks | Windows portable and non-root Docker extraction, downloads and restart persistence passed | Recorded local environments; other OS/Python combinations were configured in CI, not locally executed results |

Exact evaluation compares ordered cells, headers, table shapes, row multisets
and annotated injected errors. Canonicalization normalizes numeric formatting
and whitespace while preserving leading zeros; duplicate rows still count.
A no-table control passes only when no table is invented.

The [accuracy report](reports/ACCURACY_REPORT.md) records these example timings:

| Fixture | Recorded seconds per page |
| --- | ---: |
| Native invoice register | 2.18 |
| 50-page stress document | 2.95 |
| Scanned inventory | 30.54 |
| Five-page scanned continuations | 60.53 |

Both Tesseract and RapidOCR were available in that evaluation. Portable
engine-isolated measurements are a separate run. CPU contention, model startup,
page quality and recovery attempts affect timings; peak memory was not measured.
The 200-page input ceiling is a capability limit, not a 200-page accuracy or
performance benchmark.

Reproduce the corresponding checks from an installed source environment:

```sh
python -m pytest -q
python scripts/verify_recorded_outputs.py
python scripts/portable_ocr_check.py
npm --prefix frontend test
npm --prefix frontend run build
```

The [blind-evaluation workflow](docs/BLIND_EVALUATION.md) separates extraction
from scoring frozen saved audits after truth is supplied. An evaluator must
independently retain the run digest. The harness is implemented; no completed
independent blind result is claimed here.

## Practical Limits

OCR confidence and arithmetic agreement are evidence, not calibrated accuracy
probabilities. Engines can agree on the same wrong digit, unrelated tables can
look geometrically similar, and coincidental numeric relationships can produce
false alarms. A clean validation report does not prove correct extraction.

Handwriting, missing language packs, broken glyph maps, severe cropping,
overlapping text and extreme perspective remain difficult. Semantic header
hints emphasize English, Hindi and Telugu. Explicit ruled spans are supported
conservatively; arbitrary irregular nesting and unruled inheritance can still
require manual reconstruction.

Normal conversion runs locally after setup; source installation needs network
access for dependencies. Optional cloud vision requires configuration and
explicit opt-in and was not used for the reported results. Workspaces contain
local source files and audit data without encryption. Default serving is
loopback; optional private-LAN mode adds no authentication.

The next validation steps are independent unseen-document evaluation, measured
reviewer effort, physical source-review workflows and performance on the
intended hardware. Current fixtures and regression tests establish selected
behaviors, not universal extraction accuracy.

## Explore the Implementation

- [truecell/pipeline.py](truecell/pipeline.py): page orchestration, bounded candidate execution and audited selection.
- [truecell/profiling.py](truecell/profiling.py) and [truecell/router.py](truecell/router.py): quality signals, input limits and native/OCR routing.
- [truecell/digital.py](truecell/digital.py), [truecell/layout.py](truecell/layout.py) and [truecell/ocr.py](truecell/ocr.py): native geometry, borderless reconstruction and local recognition.
- [truecell/table.py](truecell/table.py) and [truecell/stitch.py](truecell/stitch.py): table normalization, spans, continuations and join receipts.
- [truecell/recover.py](truecell/recover.py): candidate ranking that separates extraction fidelity from printed arithmetic errors.
- [truecell/semantics.py](truecell/semantics.py), [truecell/validate.py](truecell/validate.py) and [truecell/constraints.py](truecell/constraints.py): column roles, validation and unapplied repair proposals.
- [truecell/review.py](truecell/review.py): cell evidence, the review queue, explicit edits and snapshot fingerprints.
- [truecell/checkpoint.py](truecell/checkpoint.py) and [truecell/workspace.py](truecell/workspace.py): verified resume, atomic persistence and immutable baselines.
- [truecell/api.py](truecell/api.py) and [frontend/src/App.tsx](frontend/src/App.tsx): the local API, source inspection and review workspace.
- [truecell/export.py](truecell/export.py): conservative typing, Draft/Reviewed gates and evidence-rich workbooks.
- [reports/](reports/) and [docs/BLIND_EVALUATION.md](docs/BLIND_EVALUATION.md): recorded results, scope and independent evaluation protocol.
