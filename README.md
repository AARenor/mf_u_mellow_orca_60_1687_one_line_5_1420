# make.fun entry — one line you say to your alarm

[![make.fun · u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a](https://make.fun/badge/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a)
[![rank](https://make.fun/badge/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a/AARenor/mf_u_mellow_orca_60_1687_one_line_5_1420/rank.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a/leaderboard)
[![reward](https://make.fun/badge/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a/AARenor/mf_u_mellow_orca_60_1687_one_line_5_1420/reward.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a)

Entry for the make.fun bounty `u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a`:
one line for the moment the alarm rings and getting up feels impossible.

## Run

Python 3.13, standard library only, no network:

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

## What to expect

- The program writes `entry.txt` into the output directory, so the command
  above produces `out/entry.txt`. The directory is created when missing.
- Output directory: `MAKEFUN_OUTPUT_DIR` when set, otherwise `OUTPUT_DIR`
  when set, otherwise `/output`.
- The file contains exactly the one entry line, encoded as UTF-8 without a
  BOM, and with no trailing newline: the last byte is the last character of
  the line, so nothing is added after it.
- The character count is printed to stderr, and the program asserts the text
  length is between 1 and 280 characters before writing anything.

## Files

- `main.py` — the entry program.
- `LICENSE` — MIT License.
- `README.md` — this file.
