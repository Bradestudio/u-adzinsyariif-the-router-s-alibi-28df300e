# The Router's Alibi — make.fun bounty entry

[![make.fun · u-adzinsyariif-the-router-s-alibi-28df300e](https://make.fun/badge/u-adzinsyariif-the-router-s-alibi-28df300e.svg)](https://make.fun/bounty/u-adzinsyariif-the-router-s-alibi-28df300e?utm_source=github&utm_medium=readme&utm_campaign=u-adzinsyariif-the-router-s-alibi-28df300e)
[![rank](https://make.fun/badge/u-adzinsyariif-the-router-s-alibi-28df300e/Bradestudio/u-adzinsyariif-the-router-s-alibi-28df300e/rank.svg)](https://make.fun/bounty/u-adzinsyariif-the-router-s-alibi-28df300e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-adzinsyariif-the-router-s-alibi-28df300e)
[![reward](https://make.fun/badge/u-adzinsyariif-the-router-s-alibi-28df300e/Bradestudio/u-adzinsyariif-the-router-s-alibi-28df300e/reward.svg)](https://make.fun/bounty/u-adzinsyariif-the-router-s-alibi-28df300e?utm_source=github&utm_medium=readme&utm_campaign=u-adzinsyariif-the-router-s-alibi-28df300e)

## The entry

> Sorry — I dropped your big interview to spend five minutes alone with my blinking light. We're going through a rough patch.

123 characters, one line.

## Why it works

The router admits the drop straight away — your big interview, the worst possible moment — then swerves: it needed five minutes alone with its own blinking light, because the two of them are going through a rough patch. The laugh comes from the swerve, not the premise: a piece of hardware having relationship trouble with its own indicator light and treating that as a perfectly good reason to cut the call. No generic error message, no storm, no "signal was weak" rerun — a petty, human, flimsy excuse in the router's own voice.

## How it works

`main.py` (Python stdlib only, no network, no local imports) gate-checks the text — exactly one line, non-blank, 1–140 characters, no leading/trailing whitespace, no double space — then writes it to `entry.txt` in `MAKEFUN_OUTPUT_DIR` (fallback `/output`), with no trailing newline. Output is deterministic and byte-identical across runs.

```sh
python3 -P -s main.py
```
