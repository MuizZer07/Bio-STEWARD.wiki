# ⬆️ Upgrading

```bash
steward upgrade --check            # installed, newest known, how it was installed, the exact command
steward upgrade --to 0.21.1        # runs that command after you confirm
```
`--check` makes no network call unless you add `--online`. The newest version comes from the release notices your
project received. Each release's notes, with what changed and what to do: [Changelog](https://github.com/MuizZer07/Bio-STEWARD/blob/main/CHANGELOG.md) ·
[Releases](https://github.com/MuizZer07/Bio-STEWARD/releases) · [upgrade guide](https://github.com/MuizZer07/Bio-STEWARD/blob/main/docs/guides/upgrade.md).

> **0.21.0:** a command run outside a steward repository now exits **78**, not 64. Scripts that tested for 64 must
> test for 78.
