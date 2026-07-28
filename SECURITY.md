# Security Policy

## Reporting a vulnerability

Please open a GitHub security advisory for this repository when possible. If the issue would expose credentials, private customer data, or an active exploit path, do not publish the sensitive details in a public issue.

## Trust model

This repository contains procedural instructions, not credentials or customer state. Installing a skill does not create a sandbox and does not authenticate external services.

Before installation:

1. Review `SKILL.md` and every linked file.
2. Run a static SkillSpector scan with `--no-llm`.
3. Investigate any high or critical finding before admission.
4. Confirm required tools and connectors use tenant-owned credentials.

Never commit `.env`, `auth.json`, tokens, memories, sessions, logs, state databases, or customer artifacts.
