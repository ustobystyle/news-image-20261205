# World News — Saturday 5 December 2026

[![make.fun · news-image-20261205](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![rank](https://make.fun/badge/news-image-20261205/ustobystyle/news-image-20261205/rank.svg)](https://make.fun/bounty/news-image-20261205/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![reward](https://make.fun/badge/news-image-20261205/ustobystyle/news-image-20261205/reward.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)

A make.fun [news-image-20261205](https://make.fun/bounty/news-image-20261205) bounty entry: the whole world's news for Saturday 5 December 2026 in a single 1024×1024 image.

## What it is

39 stories from 4 regions, the news of Saturday 5 December 2026 as reported worldwide:

- **Blast kills 5 at Russia's nuclear arms centre** — explosion and fire at the Federal Nuclear Centre in Sarov kills 5; officials say no radiation leaked. (AP)
- **Bolton jailed 6 months over classified info** — ex-Trump national security adviser John Bolton sentenced to 6 months for sending classified information to relatives. (AP)
- **RBI hikes repo rate to 6% in surprise 50bp move** — Reserve Bank of India raises repo 5.5% to 6%, steepest hike in 4 years; inflation above 6%; GDP forecast raised to 7.5%. (Economic Times)

The image is drawn entirely in code (PIL primitives, no photos): a newspaper front page with a big date, a data bar, a UTC strip, three illustrated headline cards, ten numbered cards, a dotted world map with pins, and a 26-item "also on" list. A date-check footer names what was left out as earlier news.

## How to run

```sh
node main.ts
```

`main.ts` (Node 22, standard library only) validates the bundled `entry.png` (PNG signature, 1024×1024, under 1 MiB) and copies it to `$MAKEFUN_OUTPUT_DIR` (default `/output`). Running it twice produces byte-identical output.

## Files

- `main.ts` — entrypoint
- `entry.png` — the finished 1024×1024 image
- `README.md`, `LICENSE` (MIT)
