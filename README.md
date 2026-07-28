# Pandora Professional Presentations

A public Hermes skill for creating professional PowerPoint and Google Slides presentations with deliberate narrative architecture, semantically useful visuals, editable output, and mandatory rendered visual QA.

## What it adds

- Source-to-slide narrative planning
- Slide-level claim, evidence, and visual mapping
- PowerPoint and Google Slides authoring guidance
- Executive, training, financial, sales, and technical deck standards
- Five rendered visual QA and correction cycles
- Full-deck contact-sheet inspection
- Delivery and Drive metadata verification
- Explicit controls against fabricated data, generic AI imagery, and credential leakage

## Inspect before installing

Treat every external skill as untrusted until reviewed:

```bash
skillspector scan https://github.com/zorrovengador/pandora-professional-presentations \
  --no-llm \
  --format json \
  --output skillspector-report.json
```

Then inspect with Hermes:

```bash
hermes skills inspect \
  https://raw.githubusercontent.com/zorrovengador/pandora-professional-presentations/main/SKILL.md
```

## Install the complete skill

Clone the repository into the active Hermes profile so the linked references and template are preserved:

```bash
HERMES_HOME="${HERMES_HOME:-$HOME/.hermes}"
git clone --depth 1 \
  https://github.com/zorrovengador/pandora-professional-presentations.git \
  "$HERMES_HOME/skills/pandora-professional-presentations"
```

If it is already installed, update it with:

```bash
git -C "${HERMES_HOME:-$HOME/.hermes}/skills/pandora-professional-presentations" pull --ff-only
```

A core-only installation from the raw `SKILL.md` is also possible, but it omits `references/` and `templates/`:

```bash
hermes skills install \
  https://raw.githubusercontent.com/zorrovengador/pandora-professional-presentations/main/SKILL.md
```

Start a new session or run:

```text
/reset
```

## Companion skills

This skill is an orchestration and quality standard. For native PowerPoint generation and infographic creation, see [`references/arsenal.md`](references/arsenal.md).

Key public sources:

- [Anthropic PPTX skill](https://skills.sh/anthropics/skills/pptx)
- [Baoyu Infographic](https://skills.sh/jimliu/baoyu-skills/baoyu-infographic)

Installing this repository does not automatically install system renderers or authenticate Google Slides, Drive, image-generation, or other SaaS connections.

## Repository structure

```text
SKILL.md
README.md
LICENSE
SECURITY.md
SECURITY_SCAN.md
references/
  arsenal.md
  qa-checklist.md
templates/
  presentation-brief.md
```

## Security and privacy

Do not commit or distribute:

- `.env`
- `auth.json`
- API keys or OAuth tokens
- customer files or examples derived from private material
- memories, sessions, logs, or state databases

Each tenant must authorize its own model and SaaS connections.

## License

MIT. See [`LICENSE`](LICENSE).
