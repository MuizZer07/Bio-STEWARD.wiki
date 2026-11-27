# 📏 How It Reports

Every check returns one of five statuses; a separate **gate** decides whether you are ready.

| Status | Meaning |
|---|---|
| 🟢 **PASS** | The declared rule held |
| 🔴 **FAIL** | A rule is violated, or an input is malformed |
| 🟡 **INCOMPLETE** | Something required is missing or marked `TBD` |
| ⚪ **UNKNOWN** | It could not be evaluated. It is never counted as a pass. |
| ➖ **NOT_APPLICABLE** | The configuration says the rule does not apply |

```mermaid
flowchart LR
  A[Plan<br/>contract · study record] --> B[Run<br/>limits · ledger]
  B --> C[Evidence<br/>diff · impact · charts]
  C --> D[Paper & talk<br/>values · figures · citations]
  D --> E{Gate}
  E -- ELIGIBLE --> F[Release · submit]
  E -- blocking --> A
  H((You)) -. signed approvals .-> B
```

- **Same files, same verdict:** the report is byte-identical JSON for the same inputs.
- **Read less, miss nothing:** `--summary` lists every non-PASS result and nothing else.
- **For CI and agents:** every read command has `--format json` with a versioned schema;
  `steward interface --format json` lists them all, with the exit codes. See [CI](https://github.com/MuizZer07/Bio-STEWARD/blob/main/docs/ci.md).
- **One rule's evidence:** `steward report FILE --rule R-xx`.
