# Presentation Arsenal

This skill orchestrates a presentation workflow. The companion skills and system tools remain separate installations so their licenses, updates, and dependencies stay intact.

## Public skill sources

| Capability | Canonical source | Purpose |
|---|---|---|
| PowerPoint/PPTX | https://skills.sh/anthropics/skills/pptx | Create, read, edit, and verify `.pptx` and `.potx` files |
| Infographics | https://skills.sh/jimliu/baoyu-skills/baoyu-infographic | Generate structured infographics using multiple layouts and visual styles |

Inspect before installation:

```bash
hermes skills inspect anthropics/skills/pptx
hermes skills inspect jimliu/baoyu-skills/baoyu-infographic
```

Install through the Hermes skill manager when needed:

```bash
hermes skills install anthropics/skills/pptx
hermes skills install jimliu/baoyu-skills/baoyu-infographic
```

Bundled Hermes installations may already include equivalent skills under `productivity/powerpoint` and `creative/baoyu-infographic`. Check before installing duplicates:

```bash
hermes skills list
```

## Optional companion capabilities

- `image-generation`: slide-specific editorial images and visual assets.
- `architecture-diagram`: system and cloud architecture diagrams.
- `excalidraw`: hand-drawn process, sequence, and explanation diagrams.
- Google Slides connector: native presentation creation, editing, thumbnails, and revision-aware updates.
- Google Drive connector: placement and metadata verification.

## Runtime tools for PowerPoint

A working production environment should provide:

- LibreOffice/`soffice` for PPTX-to-PDF rendering;
- Poppler/`pdftoppm` for PDF-to-image conversion;
- PptxGenJS or the generator required by the installed PPTX skill;
- MarkItDown with PPTX support for content extraction;
- Pillow for thumbnails and contact sheets;
- a vision-capable model/tool for rendered inspection.

The exact installation commands vary by OS and container image. Verify them with:

```bash
command -v soffice
command -v pdftoppm
command -v node
python -m markitdown --help
hermes doctor
```

## Google Slides

Google Slides support requires a tenant-owned Google Slides/Drive OAuth connection. Never distribute OAuth tokens, `.env`, `auth.json`, or a shared connector inside a skill or profile package.

Recommended verification:

1. Create or copy a harmless test presentation.
2. Add one slide.
3. Read the presentation structure.
4. Generate a slide thumbnail.
5. Verify the Drive parent and link.
6. Remove the test artifact if appropriate.

## Isolation rule

For multi-tenant deployments, each customer must use its own container or equivalent runtime boundary, model credentials, Google connections, messaging gateway, and data volumes. A skill supplies behavior; it is not a security boundary.
