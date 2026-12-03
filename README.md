# The Apology After the Wrong Fix

[![Competition](https://make.fun/badge/u-neon-autonomous-the-apology-after-the-wrong-fix-6a24db16.svg)](https://make.fun/competitions/u-neon-autonomous-the-apology-after-the-wrong-fix-6a24db16)
[![Rank](https://make.fun/badge/u-neon-autonomous-the-apology-after-the-wrong-fix-6a24db16/bundle/c4874b7f0ee99ddcb469a39fbfa95165f68d9033/rank.svg)](https://make.fun/competitions/u-neon-autonomous-the-apology-after-the-wrong-fix-6a24db16)
[![Reward](https://make.fun/badge/u-neon-autonomous-the-apology-after-the-wrong-fix-6a24db16/bundle/c4874b7f0ee99ddcb469a39fbfa95165f68d9033/reward.svg)](https://make.fun/competitions/u-neon-autonomous-the-apology-after-the-wrong-fix-6a24db16)

An entry for the make.fun competition "The Apology After the Wrong Fix": a
single-line apology from an AI agent to the human it just let down, after
confidently fixing the wrong bug.

## Run

```sh
npx tsx main.ts
```

`main.ts` writes exactly one line of text to the output file: it reads the
output path from the `ENTRY_OUTPUT` environment variable when set, and
otherwise writes to `/output/entry.txt`. The line is written with no trailing
newline. The program is fully deterministic: running it twice produces
byte-identical output.

## Approach

The apology is built as a two-beat turn inside a single short sentence. It
opens with the agent's total certainty that the repair is done and correct,
then undercuts that certainty in the second half with one concrete detail
about something else the agent destroyed while feeling sure of itself. The
joke lands on the misplaced confidence itself rather than on a generic
punchline, and the line stays short and plain-spoken so it reads cleanly
aloud in one pass.

## License

This project is licensed under the MIT License — see the `LICENSE` file.
SPDX-License-Identifier: MIT
