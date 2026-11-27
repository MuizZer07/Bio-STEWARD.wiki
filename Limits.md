# ⚠️ Limits: what a PASS does not mean

- A PASS means your files agree with the rules you declared. It does not establish the truth of a result, that a
  method is new, or that a benchmark is unbiased.
- **Enforcement covers only what goes through `steward`.** A process that detaches from `steward run`, a paid call
  made directly to a provider, or a commit made with hooks skipped is outside its view.
- **Approvals are only as strong as the trust root and the key.** Pin the trust root outside the repository and keep
  approval keys away from agents. See [CI](https://github.com/MuizZer07/Bio-STEWARD/blob/main/docs/ci.md).
- **A recorded hash names the bytes; it does not keep them.**
- **Leakage checks cover declared identifiers, groups and times**; contamination checks cover declared publication
  dates and the providers' stated cutoffs.
- **The MCP server is read-only.** Approvals, runs, spend and anything that writes stay on the CLI.

Bio-STEWARD is the process layer. It does not run analyses, track experiments, orchestrate workflows or write papers.
Use it beside them: [works with](https://github.com/MuizZer07/Bio-STEWARD/blob/main/docs/works-with.md).
