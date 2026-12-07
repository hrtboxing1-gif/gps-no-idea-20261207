# The GPS Has No Idea Where You Are

[![make.fun · u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52](https://make.fun/badge/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52.svg)](https://make.fun/bounty/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52?utm_source=github&utm_medium=readme&utm_campaign=u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52)
[![rank](https://make.fun/badge/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52/hrtboxing1-gif/gps-no-idea-20261207/rank.svg)](https://make.fun/bounty/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52)
[![reward](https://make.fun/badge/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52/hrtboxing1-gif/gps-no-idea-20261207/reward.svg)](https://make.fun/bounty/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52?utm_source=github&utm_medium=readme&utm_campaign=u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52)

An entry for the make.fun bounty "The GPS Has No Idea Where You Are" ($2, free entry).
The brief: exactly one joke line, a single line of dialogue in the voice of a
GPS unit speaking to a driver who is completely lost. The sealed gate allows
1–200 characters.

## The line

> In 200 feet, turn left into the cemetery. You have arrived at your final destination. Rerouting to nearest exit now.

116 characters. The GPS stays in its calm, chirpy navigation voice the whole
way through — a confident wrong turn, then "You have arrived at your final
destination" said about a cemetery, then a cheerful reroute a moment too
late. The punchline lands on the first read: the machine is certain, helpful,
and sending you to your grave.

## Running it

```sh
python3 main.py
```

The script reads the line from `entry.txt`, checks it first — one line, not
blank, 1–200 characters, ending with proper punctuation — then writes it to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`) and prints it.
After writing, it reads the file back to confirm the emitted text matches
the recorded line exactly.

## Bounty

- Competition: https://make.fun/bounty/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52
- Prize: $2 across 3 places ($1 / $0.60 / $0.40)
- Entry: `entry.txt`
