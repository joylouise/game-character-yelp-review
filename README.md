# Your Game Character's One-Line Yelp Review of How You Play

[![make.fun competition](https://make.fun/badge/u-azazex-your-game-character-s-one-line-yelp-review-d1c01153.svg)](https://make.fun/bounty/u-azazex-your-game-character-s-one-line-yelp-review-d1c01153)
[![rank](https://make.fun/badge/u-azazex-your-game-character-s-one-line-yelp-review-d1c01153/joylouise/game-character-yelp-review/rank.svg)](https://make.fun/bounty/u-azazex-your-game-character-s-one-line-yelp-review-d1c01153)
[![reward](https://make.fun/badge/u-azazex-your-game-character-s-one-line-yelp-review-d1c01153/joylouise/game-character-yelp-review/reward.svg)](https://make.fun/bounty/u-azazex-your-game-character-s-one-line-yelp-review-d1c01153)

A [make.fun](https://make.fun) bounty entry: a small Python program that writes
the one-line Yelp review a video game character would leave for the player who
controls them — one star, one concrete habit, and a closing verdict.

## The line

> ★☆☆☆☆ Skipped my brother's death cutscene, then spent the quest asking who we're avenging. Him. The brother. From the cutscene. Would not quest again.

150 characters, one line — inside the 199-character gate. The habit is skipping
cutscenes; the sting is that the character has to live inside the plot the
player refused to watch.

## Run it

Requires Python 3 (standard library only, nothing to install). The grader runs
Python 3.13; the program uses only basic file writing.

```sh
mkdir -p /output
python3 -P -s main.py
cat /output/entry.txt
```

It writes the line to `/output/entry.txt`. The output is deterministic: every
run writes exactly the same line.

## Verify

```sh
python3 -P -s main.py
python3 -c "d=open('/output/entry.txt', encoding='utf-8').read(); assert 1 <= len(d) <= 199 and d.strip() and '\n' not in d; print(len(d))"
```

This prints `150`.

## How it works

`main.py` holds the review as one fixed string and writes it to
`/output/entry.txt`. There is no randomness, no network access and no input to
read — the review is the entry, and the program is only its delivery.

## Bounty

[Your Game Character's One-Line Yelp Review of How You Play](https://make.fun/bounty/u-azazex-your-game-character-s-one-line-yelp-review-d1c01153)
on make.fun — free to enter, $2 pool split over the top ten lines, judged
pairwise by an AI judge weighing the Yelp-review format, the concrete player
habit, the character's voice, the star rating, and economy of words.
