<p align="center"><img src="images/logo-wordmark.svg" alt="Bio-STEWARD" width="440"></p>

<p align="center"><b>Scientific Toolkit for Engineering, Workflow Assurance, Reproducibility, and Development</b><br>
<i>The engineering and integrity layer for agentic computational biology.</i></p>

<p align="center"><img src="images/hero.svg" alt="Your agents do the science; Bio-STEWARD keeps it checkable" width="100%"></p>

> **Your agents move fast. Your science stays checkable.** Bio-STEWARD is a small command-line tool (`steward`), 24
> portable Agent Skills, a GitHub Action, pre-commit hooks and a Claude Code plugin. It keeps a deterministic record of
> what was planned, run, frozen, found and claimed, and refuses the controlled operations (runs, unsealing, spend,
> policy changes) that you did not approve.

## 🧭 Start here
| If you want to… | Read |
|---|---|
| install it and run the first check | [[Getting Started]] |
| see which mistakes it catches | [[What It Catches]] |
| understand PASS, FAIL and the gate | [[How It Reports]] |
| use it with Claude Code, Codex or Gemini | [[Working with Agents]] and [[Agent Skills]] |
| check benchmarks, studies, papers and talks | [[Research and Papers]] |
| connect several repositories | [[Many Projects]] |
| know what a PASS does **not** mean | [[Limits]] |
| move to a newer version | [[Upgrading]] |
| cite it | [[Cite]] |

## ⚡ In thirty seconds
```bash
uv tool install "git+https://github.com/MuizZer07/Bio-STEWARD.git@v0.21.1"
cd your-research-repo
steward init --skills .agents/skills
steward check --summary
```
Then ask your coding agent: **"Run the using-steward skill."**

**The principle:** deterministic checks wherever possible; agentic reasoning wherever necessary; human judgment
wherever required.

📘 The full user guide lives in the repository: [docs/index.md](https://github.com/MuizZer07/Bio-STEWARD/blob/main/docs/index.md) · everything on one page:
[What it offers](https://github.com/MuizZer07/Bio-STEWARD/blob/main/docs/capabilities.md) · [Changelog](https://github.com/MuizZer07/Bio-STEWARD/blob/main/CHANGELOG.md)
