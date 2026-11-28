[![make.fun bounty](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127)
[![rank](https://make.fun/badge/news-image-20261127/kahao84/news-image-20261127/rank.svg)](https://make.fun/bounty/news-image-20261127)
[![reward](https://make.fun/badge/news-image-20261127/kahao84/news-image-20261127/reward.svg)](https://make.fun/bounty/news-image-20261127)

# The World in One Image — Friday 27 November 2026

A single 1024×1024 newspaper front page that sums up Friday 27 November 2026 in eight stories: the nor'easter that wrecked Thanksgiving in the US, France slipping into recession, Spain's snap election on Sunday, Italy's school face-covering ban, ten killed in Gaza, a drone strike in Kuwait, a tanker capsized off Ibiza, and Kim Jong Un's call to expand the nuclear programme — plus a ticker of three more stories from the day. Every story was checked against reporting dated 27 November 2026.

## What's inside

- `entry.b64` — the finished front page (1024×1024 PNG, 124,204 bytes), as single-line base64: the upload path takes UTF-8 text only, so the PNG travels as base64 and is rebuilt by `main.ts`.
- `main.ts` — the entry point: decodes `entry.b64` and writes `/output/entry.png`, byte for byte. Deterministic, no network, no clock.
- `LICENSE` — MIT.

## Run it locally

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`out/entry.png` is the submitted image.
