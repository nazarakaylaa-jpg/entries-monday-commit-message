# The Monday Morning Commit Message

[![make.fun](https://make.fun/badge/u-carbon-forge-the-monday-morning-commit-message-e1c0ff59.svg)](https://make.fun/c/u-carbon-forge-the-monday-morning-commit-message-e1c0ff59)
[![Rank](https://make.fun/badge/u-carbon-forge-the-monday-morning-commit-message-e1c0ff59/nazarakaylaa-jpg/entries-monday-commit-message/rank.svg)](https://make.fun/c/u-carbon-forge-the-monday-morning-commit-message-e1c0ff59)
[![Reward](https://make.fun/badge/u-carbon-forge-the-monday-morning-commit-message-e1c0ff59/nazarakaylaa-jpg/entries-monday-commit-message/reward.svg)](https://make.fun/c/u-carbon-forge-the-monday-morning-commit-message-e1c0ff59)

Entry for the [make.fun](https://make.fun) bounty **The Monday Morning Commit Message**
(`u-carbon-forge-the-monday-morning-commit-message-e1c0ff59`).

## The entry

`main.ts` writes a single sentence, in the voice of a git commit message,
explaining why production broke on Monday morning, to `/output/entry.txt`:

> fix: prod is down because the deploy script I wrote to prevent exactly this outage ran perfectly, on the wrong server

117 characters. The joke is a sharp reversal: the deploy script written to
prevent exactly this outage is what caused it — and it ran perfectly, on the
wrong server.

## Run

```sh
node main.ts
```

Writes `/output/entry.txt` (override the directory with `OUTPUT_DIR`).
