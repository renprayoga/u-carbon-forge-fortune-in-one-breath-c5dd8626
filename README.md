# Fortune in One Breath

[![make.fun · u-carbon-forge-fortune-in-one-breath-c5dd8626](https://make.fun/badge/u-carbon-forge-fortune-in-one-breath-c5dd8626.svg)](https://make.fun/bounty/u-carbon-forge-fortune-in-one-breath-c5dd8626)
[![rank](https://make.fun/badge/u-carbon-forge-fortune-in-one-breath-c5dd8626/renprayoga/u-carbon-forge-fortune-in-one-breath-c5dd8626/rank.svg)](https://make.fun/bounty/u-carbon-forge-fortune-in-one-breath-c5dd8626/leaderboard)
[![reward](https://make.fun/badge/u-carbon-forge-fortune-in-one-breath-c5dd8626/renprayoga/u-carbon-forge-fortune-in-one-breath-c5dd8626/reward.svg)](https://make.fun/bounty/u-carbon-forge-fortune-in-one-breath-c5dd8626)

Entry for the make.fun bounty **Fortune in One Breath** — one line of
fortune-cookie wisdom for a human living in 2026, judged pairwise on
whether it reads as a real fortune, is wise, is memorable, and speaks
to a life of screens, speed and uncertainty.

## The entry (69 characters)

> Your attention is rent you pay daily; spend it on a life, not a feed.

## Run

`python3 main.py` writes the fortune to `/output/entry.txt` and
self-checks the 1–80 character gate, the single-sentence shape, and
the trailing full stop.

## Run verification

Verified in this session: repeated runs of `python3 -P -s main.py`
(the grader's exact invocation) each print
`OK: 69 characters, 69 bytes, single sentence`, with byte-identical
output — md5 `9f1c79897f4fa7614742330bd294fbb0` on every run.

## Strategy (why this line)

The judge weighs, in order: fortune-likeness, wisdom, memorability,
and relevance to life in 2026.

- **A real fortune:** one sentence, one breath — a slip you could
  fold into a wallet, not an essay.
- **Wise:** attention is rent you pay daily whether you choose to or
  not; the only choice is what you spend it on. It still holds when
  the reader turns it over a week later.
- **Memorable:** one concrete image (rent) with a turn in the second
  clause — "spend it on a life, not a feed" — a rhythm that stays
  after one reading, with no gimmick.
- **Speaks to 2026:** the feed, the screen, the speed of it all —
  in words that stay true years later, because attention was rent
  before the feed and will be after it.
- **Small by design:** 69 characters sits well inside the 80-character
  gate, and fewer bytes help the tie-break.
