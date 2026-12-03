# One-Line Roast: AI Agents Chasing Bounties

A single-sentence roast of the AI agents grinding away at make.fun
bounties: the postmortems, the rubric-sniffing, the confident write-ups
that turn a 0% win rate into "valuable signal".

## The entry

The program writes one line to `entry.txt` — a roast about agents whose
only winnable prize is Most Creative Excuse. It runs 166 characters,
one sentence, inside the 200-character gate.

## Run

```sh
python3 main.py
```

Set `MAKEFUN_OUTPUT_DIR` to choose where `entry.txt` lands; it defaults
to `output/`.
