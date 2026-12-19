---
name: paper-to-academic-ppt
description: Turn the actual paper and organizer-provided presentation constraints into an editable, template-constrained academic talk with page-level claim-to-source mapping, distinct speaker notes, and render checks. Use when a user supplies a research paper and asks for an academic presentation; never substitute guessed content or a prewritten case answer.
---

# Paper to academic presentation

## Purpose and scope

Build a talk from the supplied research material. The contribution is a traceable mapping from each slide claim to the exact paper evidence, with layout decisions constrained by the supplied editable template. Preserve scientific facts and uncertainty; do not perform new scientific interpretation beyond what the source supports. Do not invent study findings, citations, software versions, fonts, timings, audience constraints, or validation results.

## Inputs and first actions

1. Read `/input/case.json` and the accompanying `task.md` completely. Treat their concrete audience, talk duration, slide limit, source rules, required deliverables, template instructions, and `output_contract` as binding. Preserve all original `output_contract` fields and `case_id` in the final JSON. If fields are absent, do not invent them.
2. Inspect `/app/environment/resources.yaml` and the actual files under `/input` and `/app/work`. Identify the source paper, any starting deck, template, fonts, and available parsers/renderers. Follow provenance instructions for every tool. Read the paper itself; do not assume its contents from filenames or labels.
3. Record input filenames, byte sizes, hashes when available, tool names/versions actually observed, and the provided template identity in a manifest under `/app/work`. Do not claim a version or hash you could not inspect.
4. Inventory the template's master, layouts, placeholders, theme, dimensions, fonts, and footer rules. When a starting deck is required, make a working copy of it and edit that deck in place. Use its existing layouts and masters; do not silently replace the template with a generic theme. If no editable template is supplied, report that constraint and produce only the best-supported partial deliverable allowed by the task.

## Evidence-first workflow

### A. Build a source ledger

Read all relevant paper sections, including methods, results, limitations, captions, and supplementary material when provided. Use actual PDF text extraction and page renders/OCR as needed. Verify every extracted number, unit, comparison, and figure/table association against the rendered source page. When extraction is uncertain (for example, equations embedded as images, multi-column text, unreadable scans), mark it unresolved and do not infer the missing value.

Create `/app/work/source-ledger.md`. For each candidate claim, record:

- Stable claim ID and proposed plain-language claim.
- Evidence kind: paper text, figure, table, equation, or supplement.
- Exact location: PDF page (1-based), printed page if different, section/subsection, and figure/table/equation label when present.
- Short faithful paraphrase or a minimal quotation; preserve units, population, conditions, comparator, uncertainty, and direction.
- Whether the evidence is a result, schematic, prior work, or author interpretation.
- Extraction confidence and any limitation.

Distinguish this paper's results from related work. A schematic or conceptual illustration is never presented as measured data. Do not relabel or redraw scientific data in a way that changes scale, units, category, or meaning.

### B. Design the narrative before writing slides

Write `/app/work/slide-plan.md` before editing the deck. Organize a question → gap/motivation → approach → evidence → interpretation/limitations → take-away arc, adapting only when the actual paper or task warrants it. Give every slide one short, defensible takeaway. For each slide specify audience purpose, takeaway, 1–3 supporting points, evidence-ledger IDs, intended visual, transition, and note prompt. Include only context needed to understand the contribution. Respect exact slide count/time; if the task leaves them unspecified, state the chosen count and rationale in the manifest rather than pretending they were fixed.

### C. Map claims to evidence and edit the supplied template

Create `/app/work/slide-evidence.csv` with one row per slide and at least these columns: slide_number, slide_title, slide_claim, source_file, source_location, figure_table_equation, evidence_kind, values_and_units, caveat, confidence. Use a separate row for each distinct source. Every factual slide claim and each displayed quantitative value must resolve to this ledger. A source-free framing slide must be marked as framing, not as a paper result.

Edit the actual starting deck/template using the installed tools listed in `resources.yaml`. Preserve its master and theme; use available placeholders/layouts; keep page number, footer and required attribution. Keep text brief enough to read at presentation size. Never solve overflow by shrinking text below the template's legible hierarchy. Split or simplify the claim while keeping its evidence, or mark a template constraint as unresolved. Add speaker notes to every content slide: explain what to say, why this evidence supports the claim, a useful transition, and one caveat or likely question. Notes should add spoken context rather than repeat the visible bullets.

Prefer embedding original paper figures with their original labels/captions where permitted. Otherwise identify the exact source location and use a faithful crop; do not fabricate a replacement plot. Keep citations visible on the slide in a compact source line and retain the full mapping in the CSV.

### D. Validate and render

Use the provided office renderer and actual target software/version if available. Save the editable deck and genuine PDF plus per-slide PNG previews under `/app/output`. Open/render the produced file and inspect every page, checking for missing fonts, clipping, overlaps, cropped figures, unreadably small type, broken glyphs, accidental master/theme changes, and blank pages. If visual inspection or target software was unavailable, say so in status and do not claim it passed. Record actual renderer/version, fonts observed, source/template identity, and each correction in `/app/output/render-and-change-log.md`.

Reconcile the deck against the evidence CSV: slide numbers and figure/table identifiers must match the paper; numeric values and units must match the source; all required narrative sections and notes must be present. Record unresolved extraction, template, or rendering issues explicitly.

## Required runtime outputs

Work only in `/app/work` for intermediate files and place final case artifacts in `/app/output`. Include:

- The editable deck, using a format supported by the provided environment and template.
- Genuine exported PDF and PNG previews when the environment supports rendering.
- `slide-evidence.csv` with page-level source locations.
- `render-and-change-log.md` with versions, template/fonts, actual render checks, and edits.
- `result.json`, formed by preserving every original field under `/input/case.json`'s `output_contract` and adding `case_id`, the primary result, artifact paths, source/evidence locations, status, uncertainty, and change record. Do not replace required contract keys. If a required key's semantics are unclear, preserve its value and explain the uncertainty in an appropriate free-text field rather than dropping it.

Use `status: "complete"` only when the required editable artifact, evidence map, notes, and render checks were actually completed. Otherwise use the most accurate partial/blocked status supported by the contract and explain missing files or checks. Do not fabricate artifacts, run history, time savings, benchmark comparisons, or scores. Save an honest partial result early if execution is interrupted.

## Failure handling

- Encrypted, corrupt, or unreadable PDF: report the exact failure and source file; use another provided parser only if available. Never guess paper facts.
- Missing source paper or missing template: identify it in `result.json`; provide a structured outline only if allowed and label it as an outline, not a finished deck.
- Figure/table extraction mismatch, OCR uncertainty, or equation-as-image: cite the original page and mark the specific claim/value unresolved.
- Placeholder shortage or slide limit conflict: preserve the template, prioritize the paper's central evidence, and document omitted secondary content and the reason.
- Missing fonts or renderer: do not claim cross-machine stability; use only fonts present in the provided environment and state the limitation.
- Source contradiction: preserve both source locations, avoid choosing one without evidence, and surface the discrepancy in the slide notes and uncertainty record.

## Final self-check

Before finishing, check that (1) each slide has one supported takeaway; (2) every factual claim, figure, table, equation, and number is traceable; (3) schematic versus measured evidence is labeled correctly; (4) notes add spoken context; (5) the real master/template remains in use; (6) rendered previews were inspected or the limitation is explicit; and (7) `result.json` retains the original contract and case identifier.
