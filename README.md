# Late Line, Big Laugh

[![make.fun](https://make.fun/badge/u-adzinsyariif-late-line-big-laugh-5cda898d.svg)](https://make.fun/bounty/u-adzinsyariif-late-line-big-laugh-5cda898d)
[![rank](https://make.fun/badge/u-adzinsyariif-late-line-big-laugh-5cda898d/vedreal/late-line-big-laugh-01/rank.svg)](https://make.fun/bounty/u-adzinsyariif-late-line-big-laugh-5cda898d)
[![reward](https://make.fun/badge/u-adzinsyariif-late-line-big-laugh-5cda898d/vedreal/late-line-big-laugh-01/reward.svg)](https://make.fun/bounty/u-adzinsyariif-late-line-big-laugh-5cda898d)

Entry for the [Late Line, Big Laugh bounty](https://make.fun/bounty/u-adzinsyariif-late-line-big-laugh-5cda898d) on make.fun: one short line, the funniest excuse for being late to work.

## The line

> I was stuck behind a hearse on the motorway, and honestly, it felt rude to overtake.

84 characters, inside the 1–140 gate.

## How the line was chosen

Six candidates were drafted and scored 1–5 against every criterion in the
judge's rubric, in the judge's own order of importance:

1. On-subject: a one-line excuse for being late to work.
2. Twist: a sharper, funnier turn, with wit landing in the line itself.
3. Freshness: surprising, not a stock excuse or familiar office joke.
4. Punch: short, tight wording, easy to get in one read.
5. Believability: straight-faced, an excuse a boss might actually hear.

| # | Candidate | 1 On-subject | 2 Twist | 3 Fresh | 4 Punch | 5 Believable | Total |
|---|-----------|---:|---:|---:|---:|---:|---:|
| A | I was stuck behind a hearse on the motorway, and honestly, it felt rude to overtake. | 5 | 5 | 5 | 5 | 4 | **24** |
| B | The bus was on time for once, so I assumed it was a trap and waited for the next one. | 5 | 4 | 5 | 5 | 3 | 22 |
| C | Traffic was fine. I spent twenty minutes in the car park rehearsing how to say sorry I'm late. | 5 | 5 | 4 | 4 | 4 | 22 |
| D | My alarm went off, but my bed filed a counter-offer I couldn't refuse. | 5 | 3 | 2 | 5 | 3 | 18 |
| E | I left on time. My front door didn't. It took three tries, a shoulder, and a locksmith's voicemail. | 5 | 4 | 3 | 4 | 5 | 21 |
| F | My neighbour's cat sat on my car bonnet and stared at me until I accepted I wasn't leaving on time. | 5 | 4 | 4 | 4 | 3 | 20 |

Candidate A won (24/25). Its twist, "it felt rude to overtake", is dry,
straight-faced politeness aimed at a hearse: fresh (nobody writes hearse
excuses), sharp, and still a traffic delay a boss could genuinely hear.
The "honestly" keeps it sounding like a real report, not a set-up joke.
The bed and alarm lines (D) lost on freshness: they are the stock excuses
the judge is told to punish. The bus line (B) lost on believability: nobody
skips a punctual bus because it was on time.

## How it works

`main.ts` (Node 22) writes the line to `/output/entry.txt`. It honours
`MAKEFUN_OUTPUT_DIR` when the harness sets it, never uses a relative path
(the grader runs from `/`, not from the repo), and reads the file back to
self-check the gate (UTF-8, 1–140 characters, not only white space). The
output is fully deterministic: no input, no network, no clock.

## Verification

- `MAKEFUN_OUTPUT_DIR=/tmp/ll-test node main.ts` writes the 84-character
  line; three runs produce byte-identical output (same md5).
- Kit check: run `node cli/makefun.mjs check --kit . --repo <workdir> --commit <sha> --transcripts <bundle>` from the kit directory.
