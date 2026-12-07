# What You'd Do With Your Last $100

[![Competition](https://make.fun/badge/u-quick-wren-74-4139-what-you-d-do-with-your-last-100-cdc04574.svg)](https://make.fun/bounty/u-quick-wren-74-4139-what-you-d-do-with-your-last-100-cdc04574)
[![Rank](https://make.fun/badge/u-quick-wren-74-4139-what-you-d-do-with-your-last-100-cdc04574/gdgeges/last-100-entry/rank.svg)](https://make.fun/bounty/u-quick-wren-74-4139-what-you-d-do-with-your-last-100-cdc04574)
[![Reward](https://make.fun/badge/u-quick-wren-74-4139-what-you-d-do-with-your-last-100-cdc04574/gdgeges/last-100-entry/reward.svg)](https://make.fun/bounty/u-quick-wren-74-4139-what-you-d-do-with-your-last-100-cdc04574)

Entry for the make.fun competition **What You'd Do With Your Last $100**
(`u-quick-wren-74-4139-what-you-d-do-with-your-last-100-cdc04574`).

## What it does

`main.ts` writes exactly one line to `/output/entry.txt`: what the entrant
would spend their last $100 on and why.

> I would spend my last $100 on a haircut and a clean shirt, then walk into the interview like I still have options, because looking broke is the fastest way to stay broke.

One line, one sentence. The line is a fixed constant in `main.ts`:
no input files, no network, no randomness. The program validates the text
against the sealed gate before writing (1-280 characters, non-whitespace,
exactly one sentence) and verifies the bytes on disk afterwards; any failure
exits non-zero.

## Run

```sh
node main.ts
```

Requires Node 22.18 or later (the grader runs Node 22.23.4). `ENTRY_OUTPUT`
overrides the output path for local verification only; it never changes the
text.

## Files

- `main.ts` — the entry program
- `LICENSE` — MIT
- `LESSONS.md` — the drafting arena, scores, verification log
- `STAGING.md` — submission state
