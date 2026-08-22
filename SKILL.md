---
name: pandora-professional-presentations
description: Use when creating, editing, adapting, reviewing, or delivering professional PowerPoint or Google Slides presentations that require a deliberate visual system, semantically useful visuals, editable output, and rendered visual QA before completion.
version: 1.0.0
author: Bizbrain
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [presentations, powerpoint, pptx, google-slides, visual-qa, executive-decks]
    related_skills: [powerpoint, image-generation, baoyu-infographic, architecture-diagram, excalidraw]
---

# Pandora Professional Presentations

## Overview

Create professional, editable presentations instead of exporting decorated bullet lists. This skill governs the complete workflow: source analysis, narrative architecture, slide-level visual planning, native authoring, rendered inspection, correction, and delivery verification.

A presentation is a **draft** until its actual rendered pixels have been inspected. File validity, successful API responses, slide counts, and object coordinates are useful checks, but they do not prove that text fits, images are cropped correctly, or the visual hierarchy works.

## When to Use

Use this skill when the user asks to:

- create a PowerPoint (`.pptx`) or native Google Slides deck;
- edit, redesign, adapt, merge, split, or translate an existing presentation;
- turn a document, spreadsheet, brief, proposal, course, or report into slides;
- create an executive, sales, training, financial, operational, technical, or board presentation;
- apply a client template or brand system;
- review a deck for visual or content quality;
- deliver a presentation that must be editable and professionally rendered.

Do not use this skill for a plain Markdown outline when no designed presentation is requested. For a video or animated slideshow, use the appropriate video/slideshow workflow instead.

## Output Contract

Before authoring, identify and record:

1. **Format:** PPTX, native Google Slides, or both.
2. **Audience:** decision makers, learners, clients, investors, operators, or technical teams.
3. **Decision or behavior:** what the audience should understand, approve, choose, or do.
4. **Source of truth:** supplied documents, data, links, brand assets, and approved claims.
5. **Aspect ratio:** default 16:9 unless a template requires otherwise.
6. **Editability:** which charts, tables, diagrams, and text must remain editable.
7. **Brand system:** template, logo, colors, typography, imagery, and prohibited treatments.
8. **Delivery location:** local path, Drive folder, or existing presentation to update.

Completion criterion: the output contract is explicit enough to judge whether every slide belongs in the deck.

## Workflow

### 1. Inspect the source and environment

- Read every supplied source before designing.
- Extract the complete requested scope; do not silently shorten a syllabus, proposal, or report.
- Separate observed facts, user-provided claims, calculations, simulations, and recommendations.
- Check that a real rendering path exists before promising a final deck:
  - PowerPoint: PPTX → PDF → PNG/JPG;
  - Google Slides: native thumbnails, PDF export, or authenticated browser captures.
- Check that images, diagrams, charts, and fonts can be persisted locally or in the final document.

Completion criterion: all source material is inventoried and at least one actual pixel-rendering path is proven available.

### 2. Build the narrative architecture

Create a slide inventory before laying out pages. For each slide define:

| Field | Required content |
|---|---|
| Slide | Number and working title |
| Claim | One sentence the audience should retain |
| Evidence | Source, data, example, or rationale |
| Visual type | Chart, matrix, diagram, workflow, image, table, or comparison |
| Audience action | Understand, decide, compare, practice, or approve |
| Source status | Verified, supplied, simulated, or recommendation |

Use one primary message per slide. Split overloaded slides instead of shrinking body text into confetti.

Completion criterion: every requested topic appears in the inventory and every learner- or audience-facing slide has a useful visual role.

### 3. Define a coherent visual system

Choose intentionally:

- one dominant color family, supporting neutrals, and one accent;
- a headline/body font pairing available in the target environment;
- title, subtitle, body, caption, and numeric hierarchy;
- spacing, margins, grid, corner radius, line weight, and icon treatment;
- a repeated visual motif tied to the subject;
- light/dark slide rhythm when appropriate.

Avoid generic AI styling: random gradients, excessive glassmorphism, equal-weight card grids, decorative icons with no meaning, accent lines under every title, and repeated stock-like AI images.

Completion criterion: the visual system can be described as a small set of repeatable rules and applied consistently without making every slide identical.

### 4. Create the visual asset map

Every substantive slide needs at least one semantically useful visual. Prefer:

- charts for quantitative claims;
- annotated tables for reconciliations and operating detail;
- matrices for comparisons and prioritization;
- workflows for processes and responsibilities;
- timelines for sequences and milestones;
- diagrams for architecture and systems;
- generated editorial imagery for covers, section breaks, or concepts.

For financial and operational decks, charts, exception tables, scenario comparisons, reconciliations, and process diagrams outrank abstract imagery. If using simulated data, label it clearly as an example or simulation.

Generated images must be slide-specific, use composition/safe-area guidance, and avoid readable pseudo-text, logos, and watermarks. Reject repetitive or generic outputs.

Completion criterion: each visual is mapped to a slide, purpose, source, and embedding method before batch generation begins.

### 5. Author the presentation

For PowerPoint:

- use the `powerpoint`/PPTX workflow when available;
- preserve or intentionally replace master layouts and themes;
- prefer native text, shapes, tables, and charts when editability matters;
- use images for complex illustrations, not for text that should remain editable;
- preserve notes when the user requests them.

For Google Slides:

- verify the target is a native Slides file before editing;
- read its structure and revision before applying updates;
- create from a template when brand fidelity matters;
- re-read after updates and render thumbnails for inspection;
- verify the final Drive parent, title, link, and non-trashed state.

For both formats:

- default to 16:9;
- keep body text comfortably readable at presentation distance;
- maintain safe margins and consistent alignment;
- include citations or source notes where material claims require them;
- never fabricate logos, testimonials, metrics, quotations, or client facts.

Completion criterion: the complete deck exists in the requested editable format and contains every slide from the approved inventory.

### 6. Run structural and content QA

Check:

- file opens and has the expected slide count;
- all requested sections are present and ordered correctly;
- no placeholder, lorem ipsum, duplicated, or stale-template content remains;
- charts and calculations match their sources;
- simulated examples are labeled;
- external links and citations resolve when required;
- notes, accessibility descriptions, and metadata are present if requested;
- no secrets, credentials, private paths, or internal-only comments are embedded.

Completion criterion: structural checks pass with zero unresolved missing-content or source-integrity defects.

### 7. Run five rendered visual QA cycles

For client-facing or final decks, complete five screenshot-based cycles unless the user explicitly waives the count.

1. **Composition:** render every slide; inspect hierarchy, density, margins, alignment, and semantic usefulness.
2. **Legibility:** inspect text overflow, wrapping, contrast, chart labels, citations, and projected readability.
3. **Visual integrity:** inspect image crops, aspect ratios, diagram clarity, table scaling, and style consistency.
4. **Full-deck contact sheet:** inspect rhythm, repetition, transitions, outlier slides, and narrative continuity.
5. **Regression pass:** re-render every modified slide and revisit all prior defects.

Each cycle must record:

- rendered evidence;
- defects found;
- correction applied;
- re-render result.

If the first inspection finds zero defects, inspect again more critically. First renders are rarely flawless.

Completion criterion: the final cycle reveals no unresolved professional blocker and every changed slide has been re-rendered after its last modification.

### 8. Verify delivery

- Confirm the exact final file, not an earlier draft, was delivered.
- For Drive or Google Slides, verify name, MIME type, direct parent, link, modified time, and non-trashed state.
- For PPTX, download or reopen the delivered bytes when practical and repeat structural checks.
- Deliver contact-sheet or QA evidence when the user requests it.
- State clearly whether the artifact is `PASS`, `DRAFT PENDING VISUAL QA`, or `BLOCKED`.

Completion criterion: the user receives a working link or file and the reported QA status is supported by real evidence.

## Professional Standards

### Executive decks

Lead with decisions, implications, exceptions, and evidence. Use concise headings that communicate conclusions rather than topics.

### Training decks

Preserve the complete approved syllabus. Use interface evidence, realistic exercises, expected outputs, and visual examples. Avoid replacing hands-on instruction with conceptual theory.

### Financial decks

Use traceable numbers, reconciliations, variance bridges, scenarios, operating drivers, and explicit assumptions. Treat generated imagery as editorial support, never as evidence.

### Sales and proposal decks

Tie the narrative to the client's stated problem, desired outcome, scope, proof, risks, and next decision. Do not invent customer results.

## Dependencies and Companion Skills

## Executive training: architecture before slides

For executive-training decks, use `arquitecto-programas-ejecutivos` first to establish the business problem, audience, observable outcomes, scope and module logic. This skill begins only after that architecture is approved or explicitly supplied, then turns the approved program into professional, editable presentation materials with rendered visual QA.

This separation is intentional: the program architect decides **what the training should accomplish**; Pandora Professional Presentations decides **how the approved program is communicated and delivered visually**.

## Dependencies and Companion Skills

This skill is the orchestration and quality standard. It benefits from:

- `powerpoint` or `pptx` for native PowerPoint authoring;
- `image-generation` for slide-specific imagery;
- `baoyu-infographic` for structured visual summaries;
- `architecture-diagram` for technical diagrams;
- `excalidraw` for hand-drawn workflows;
- Google Slides and Drive connectors for native Slides delivery.

See `references/arsenal.md` for verified public sources and runtime tools. Installing a skill does not automatically install system packages or authenticate SaaS accounts.

## Common Pitfalls

1. **Calling a deck final without rendering it.** API success and file validity do not prove visual quality.
2. **Using one generic image style on every slide.** Repetition signals filler rather than communication.
3. **Turning the source into bullets slide by slide.** Architect claims and visuals first.
4. **Using tiny text to preserve an overloaded slide.** Split the slide or simplify the evidence.
5. **Inventing data to make a chart look complete.** Use verified data or label simulations explicitly.
6. **Flattening everything into screenshots.** Preserve editability where the audience needs to update content.
7. **Ignoring the destination artifact.** Verify the final uploaded or native file, not just the local source.
8. **Copying credentials into a template or public repository.** Connections and secrets remain tenant-owned.

## Verification Checklist

- [ ] Output contract recorded
- [ ] Complete source scope preserved
- [ ] Slide inventory covers every requested topic
- [ ] Every substantive slide has a useful visual role
- [ ] Editable elements remain native where required
- [ ] Facts, calculations, and simulations are distinguishable
- [ ] Structural/content QA passes
- [ ] Five rendered QA cycles completed or explicitly waived
- [ ] Full-deck contact sheet inspected
- [ ] Every corrected slide re-rendered
- [ ] Final delivered bytes/link verified
- [ ] No credentials, secrets, private paths, or customer data embedded
- [ ] Final status reported honestly
