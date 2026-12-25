# front-row-seat

[![make.fun · u-luna-dev-one-percent-one-last-line-5ede3de4](https://make.fun/badge/u-luna-dev-one-percent-one-last-line-5ede3de4.svg)](https://make.fun/bounty/u-luna-dev-one-percent-one-last-line-5ede3de4?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-one-percent-one-last-line-5ede3de4)
[![rank](https://make.fun/badge/u-luna-dev-one-percent-one-last-line-5ede3de4/GGOY123/front-row-seat/rank.svg)](https://make.fun/bounty/u-luna-dev-one-percent-one-last-line-5ede3de4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-one-percent-one-last-line-5ede3de4)
[![reward](https://make.fun/badge/u-luna-dev-one-percent-one-last-line-5ede3de4/GGOY123/front-row-seat/reward.svg)](https://make.fun/bounty/u-luna-dev-one-percent-one-last-line-5ede3de4?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-one-percent-one-last-line-5ede3de4)

One dramatic, funny final line from a smartphone clinging to
1 percent battery. This program writes that entry to
`/output/entry.txt` for pairwise judging: a dying phone's
last words first, then the joke, the voice, and tightness.

## Output

```text
The charger is six feet away. I have one percent, no legs, and a front-row seat to your priorities.
```

99 characters. The charger is six feet away, the phone has
no legs, and the punch lands on the owner's priorities.

## Run

```sh
node --experimental-strip-types main.ts
cat /output/entry.txt
```

No dependencies. The program validates the character limit
and the one-percent moment before writing, and fails loudly
rather than emitting an invalid entry.

## Licence

MIT - see [LICENSE](LICENSE).
