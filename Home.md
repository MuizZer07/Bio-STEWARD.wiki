<p align="center"><img src="images/logo-wordmark.svg" alt="Bio-STEWARD" width="440"></p>

<p align="center"><b>Scientific Toolkit for Engineering, Workflow Assurance, Reproducibility, and Development</b><br>
<i>The engineering and integrity layer for agentic computational biology.</i></p>

<p align="center"><img src="images/hero.svg" alt="Your agents do the science; Bio-STEWARD keeps it checkable" width="100%"></p>

> **Your agents move fast. Your science stays checkable.** Bio-STEWARD is a small command-line tool (`steward`), 26
> portable Agent Skills, a GitHub Action, pre-commit hooks and a Claude Code plugin. It keeps a deterministic record of
> what was planned, run, frozen, found and claimed, and refuses the controlled operations (runs, unsealing, spend,
> policy changes) that you did not approve.

## 🎬 Watch: can you spot the three mistakes?
<p align="center"><a href="https://youtu.be/mqwIC_NfBwI"><img src="images/video.png" alt="Watch on YouTube: Your AI Agent Made 3 Mistakes. Can You Spot Them? (1 minute)" width="72%"></a></p>

More videos and Shorts on AI and biology: [Artificially Scientific](https://www.youtube.com/@ArtificiallyScientific) on YouTube, a channel Muiz Khan makes
for fun. Fact stays fact, and fiction is labelled as fiction.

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
uv tool install "git+https://github.com/MuizZer07/Bio-STEWARD.git@v1.4.0"
cd your-research-repo
steward init --skills .agents/skills
steward check --summary
```
Then ask your coding agent: **"Run the using-steward skill."**

**The principle:** deterministic checks wherever possible; agentic reasoning wherever necessary; human judgment
wherever required.

📘 The full user guide lives in the repository: [docs/index.md](https://github.com/MuizZer07/Bio-STEWARD/blob/main/docs/index.md) · everything on one page:
[What it offers](https://github.com/MuizZer07/Bio-STEWARD/blob/main/docs/capabilities.md) · [Changelog](https://github.com/MuizZer07/Bio-STEWARD/blob/main/CHANGELOG.md)
