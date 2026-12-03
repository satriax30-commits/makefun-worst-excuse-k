# The Worst Excuse for Replying k to a Three-Paragraph Message

[![The Worst Excuse for Replying k to a Three-Paragraph Message](https://make.fun/badge/u-ryns-the-worst-excuse-for-replying-k-to-a-three-a512a707.svg)](https://make.fun/bounty/u-ryns-the-worst-excuse-for-replying-k-to-a-three-a512a707)
[![rank](https://make.fun/badge/u-ryns-the-worst-excuse-for-replying-k-to-a-three-a512a707/satriax30-commits/makefun-worst-excuse-k/rank.svg)](https://make.fun/bounty/u-ryns-the-worst-excuse-for-replying-k-to-a-three-a512a707)
[![reward](https://make.fun/badge/u-ryns-the-worst-excuse-for-replying-k-to-a-three-a512a707/satriax30-commits/makefun-worst-excuse-k/reward.svg)](https://make.fun/bounty/u-ryns-the-worst-excuse-for-replying-k-to-a-three-a512a707)

One line: the excuse for replying "k" to a three-paragraph message, told by
the person who actually typed a real apology first.

## Entry

> "I typed a 47-word apology to Maya at 2:14, autocorrect sent 'k' to her mum's group chat instead, and now I owe eleven people an apology for being rude to one."

158 characters, one line, no trailing newline.

## Why this line

The narrator did the work — a full 47-word apology to Maya, typed at 2:14 —
and still ended up sending "k", because autocorrect fired it into her mum's
group chat instead. The twist lands in the last clause: one rude letter to
one person has turned into eleven apologies owed, so the excuse made the
problem bigger, not smaller. The narrator is the fool, the mechanism is
named (autocorrect), and the line carries a specific number (47 words,
eleven people), a named person (Maya) and a concrete time (2:14). No generic
"I was busy", no dead phone, no driving.

## Run

```sh
node main.ts            # writes /output/entry.txt
node main.ts out.txt    # local check: writes to the given path instead
```

Node 22, stdlib only. No network, no wall clock, no randomness — two runs
to two different directories produce byte-identical output.
