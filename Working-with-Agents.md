# 🤖 Working with Agents

Bio-STEWARD is the guardrail around the agents, not an agent itself. It calls no model.

| You want | Command | Guide |
|---|---|---|
| where you left off, and what waits | `steward next` | [next and tidy](https://github.com/MuizZer07/Bio-STEWARD/blob/main/docs/guides/next-and-tidy.md) |
| one feed of what changed | `steward notifications` | [next and tidy](https://github.com/MuizZer07/Bio-STEWARD/blob/main/docs/guides/next-and-tidy.md) |
| a run that stops at memory, time, hang or disk limits | `steward run [limits] -- CMD` | [quick start](https://github.com/MuizZer07/Bio-STEWARD/blob/main/docs/quickstart.md) |
| approvals only you can give | `steward authorize prepare` / `sign` / `sign-pending` | [signing ahead](https://github.com/MuizZer07/Bio-STEWARD/blob/main/docs/guides/signing-ahead.md) |
| a brief for another agent | `steward task brief TASK --for codex\|gemini\|claude` | [dispatching](https://github.com/MuizZer07/Bio-STEWARD/blob/main/docs/guides/dispatch.md) |
| another agent to review a task, headless | `steward task dispatch TASK --to codex\|antigravity` | [dispatching](https://github.com/MuizZer07/Bio-STEWARD/blob/main/docs/guides/dispatch.md) |
| supervised sprints of agent tasks | `steward sprint …` | [sprints](https://github.com/MuizZer07/Bio-STEWARD/blob/main/docs/guides/sprint.md) |
| what your sessions cost per task | `steward tokens report` | [tokens](https://github.com/MuizZer07/Bio-STEWARD/blob/main/docs/guides/tokens.md) |
| decisions and open questions | `steward decisions` | [decisions](https://github.com/MuizZer07/Bio-STEWARD/blob/main/docs/guides/decisions.md) |
| a session handoff | `steward session close` / `session start` | [single project](https://github.com/MuizZer07/Bio-STEWARD/blob/main/docs/guides/single-project.md) |

**Approvals stay yours.** Spend, unsealing, amendments and policy changes are git tags signed with your SSH key. An
agent can prepare one but never sign it.

**A toolkit fault?** `steward issue --from-last-error` files it, screened, with no network call. See
[report a defect](https://github.com/MuizZer07/Bio-STEWARD/blob/main/docs/guides/report-a-defect.md).
