# 🚀 Getting Started

## 1. Install
Bio-STEWARD needs Python 3.11 or newer. Install it as a tool, from a release tag:
```bash
uv tool install "git+https://github.com/MuizZer07/Bio-STEWARD.git@v0.21.1"
# or: pipx install "git+https://github.com/MuizZer07/Bio-STEWARD.git@v0.21.1"
steward --version
```
It is a development tool, never a runtime dependency of your analysis. To pin it in a requirements file:
`bio-steward @ git+https://github.com/MuizZer07/Bio-STEWARD.git@v0.21.1`.

## 2. Set up a repository
```bash
cd your-research-repo
steward init --skills .agents/skills          # Claude Code: --skills .claude/skills
```
`init` writes `steward.toml`, templates and the Agent Skills you choose. It never overwrites a file.

## 3. Run the first check
```bash
steward check --summary
```
`--summary` lists every result that needs action and nothing else. One rule in full: `steward check --rule R-10`.
Why a rule exists: `steward explain R-10`.

## 4. Hand it to your agent
Ask your coding agent: **"Run the using-steward skill."** It runs the checks, reads the result and tells you what is
ready. See [[Working with Agents]].

## 5. Try it on real data
```bash
steward example biology my-example && cd my-example && steward check --summary
```
A public GEO series (GSE7621, 25 samples) is fetched with its checksum, its samples are checked, a pre-written
analysis is run and its tables and paper numbers are traced. Break something on purpose and watch the check catch it:

| Break it on purpose | The check says |
|---|---|
| 🧬 a spreadsheet turns a gene symbol into `7-Sep` | ❌ R-83: a gene symbol that looks like a date |
| 🧪 one sample's `control` becomes `Control` | ❌ R-75: a value not allowed for `condition` |
| 📄 the paper stops naming GSE7621 | ⚠️ R-85: the data-availability statement does not name it |
| 💾 one byte of the downloaded matrix changes | ❌ R-75: differs from the sha256 recorded at fetch |

Next: [Quick start](https://github.com/MuizZer07/Bio-STEWARD/blob/main/docs/quickstart.md) · [Quick start for a paper](https://github.com/MuizZer07/Bio-STEWARD/blob/main/docs/quickstart-paper.md) ·
[Quick start for a talk](https://github.com/MuizZer07/Bio-STEWARD/blob/main/docs/quickstart-talk.md) · [Troubleshooting](https://github.com/MuizZer07/Bio-STEWARD/blob/main/docs/troubleshooting.md)
