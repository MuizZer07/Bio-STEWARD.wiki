# 🧰 Agent Skills

The skills follow the open [Agent Skills](https://agentskills.io/) format and work with any agent that reads
`SKILL.md` or `AGENTS.md` (Claude Code, Codex, Gemini and others).

| Kit | Skills | For |
|---|---|---|
| **core** | using-steward, task-lifecycle, benchmark-contract, prior-work-grounding, signature-and-attribution, negative-results, run-estimate, no-paid-tests, change-impact, red-team-review, container-release, dependency-upgrade | every project |
| **paper** | paper-kit, number-crosscheck, figures-and-tables, manuscript-drafting, manuscript-review, submission-readiness | manuscripts |
| **talk** | presentation-planning, presentation-building, presentation-review | talks |
| **research** | research-review | literature reviews, novelty, gaps, dead ends |
| **manage** | progress-audit | "Progress Audit" |

```bash
steward init --skills .agents/skills --kits core,research     # install only the kits you use
steward skills list                                            # what is installed, and whether each copy is current
```
Agents preload every installed skill's description, so each kit has a word budget checked in CI: the always-loaded
part is about 435 words.
