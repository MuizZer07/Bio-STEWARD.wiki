# ❓ FAQ

**Does it call an AI model or send my data anywhere?**
No. The checks are deterministic and local. Network calls happen only when you ask: `steward data fetch`, citation
lookups (optional), `steward upgrade --check --online`.

**Does it replace Nextflow, Snakemake, DVC or an experiment tracker?**
No. It records and checks what they produce. See [works with](https://github.com/MuizZer07/Bio-STEWARD/blob/main/docs/works-with.md).

**Which agents does it work with?**
Any agent that reads `AGENTS.md` or `SKILL.md`: Claude Code, Codex, Gemini and others. See [[Agent Skills]].

**Is it on PyPI?**
Not yet. Install from a release tag (see [[Getting Started]]). PyPI follows the stable 1.0 release.

**Is there a VS Code extension?**
It is in development and will be published once the CLI and the extension reach 1.0.

**Found a bug or have an idea?**
Open an [issue](https://github.com/MuizZer07/Bio-STEWARD/issues). See [Contributing](https://github.com/MuizZer07/Bio-STEWARD/blob/main/CONTRIBUTING.md) and
[Security](https://github.com/MuizZer07/Bio-STEWARD/blob/main/SECURITY.md).
