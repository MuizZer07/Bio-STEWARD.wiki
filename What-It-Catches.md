# 🔎 What It Catches

<p align="center"><img src="images/demo.svg" alt="steward check catching a leaked donor, a changed GEO input and contaminated LLM test cases" width="92%"></p>

| | Failure | How Bio-STEWARD catches it |
|---|---|---|
| 🧪 | **A split that leaks donors, patients or studies** | the benchmark contract fixes splits before results; group, ID and time overlap are checked (R-45, R-49) |
| 🔢 | **A number in the abstract that no longer matches the result file** | every reported number comes from a values registry tied to result files (R-10, R-40) |
| 🧬 | **A re-downloaded GEO series that silently changed** | study records fingerprint inputs and name every paper that cites a stale study (R-75) |
| 🤖 | **LLM test cases public before the model's training cutoff** | test cases dated against each model's stated cutoff (possible exposure, not proof of training); no self-judging (R-78) |
| 📚 | **A citation an AI made up** | each DOI or PMID resolved once and its title recorded; a mismatched title fails (R-77, optional) |
| 🔒 | **A held-out set read too early, a protocol changed after results** | freeze and seal; amendments and unsealing need your signed approval (R-35 – R-39) |
| 💸 | **A paid API loop running overnight** | the spend guard refuses calls past the cap or your signed budget (R-34) |
| 🧭 | **Decisions, reviews and dead ends lost in a chat** | research records: literature reviews, novelty maps, gaps and dead-end reviews (R-76) |

Every rule: `steward explain R-xx`, or the [rule reference](https://github.com/MuizZer07/Bio-STEWARD/blob/main/docs/reference/rules.md).
