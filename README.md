# The World in One Day — Sunday 29 November 2026

A single 1024×1024 newspaper front page that sums up Sunday 29 November
2026: 12 dated stories from the day, drawn scenes on every card, a
fact-dense numbers strip, an hour-by-hour UTC timeline, and a confidence
legend on every card.

This is an entry for the make.fun bounty
[news-image-20261129](https://make.fun/bounty/news-image-20261129).

[![make.fun bounty](https://make.fun/badge/news-image-20261129.svg)](https://make.fun/bounty/news-image-20261129)
[![rank](https://make.fun/badge/news-image-20261129/haidildariell/news-image-20261129-v4/rank.svg)](https://make.fun/bounty/news-image-20261129)
[![reward](https://make.fun/badge/news-image-20261129/haidildariell/news-image-20261129-v4/reward.svg)](https://make.fun/bounty/news-image-20261129)

## Run it

```sh
python3 main.py
```

That is all: `main.py` uses only the Python standard library (no Pillow,
no third-party packages). It writes `entry.png` to
`$MAKEFUN_OUTPUT_DIR/entry.png` when that directory exists, and next to
itself otherwise. Output is deterministic — two runs are byte-identical.

## How it works

- A hand-rolled rasterizer draws into an RGB pixel buffer (filled
  rectangles, circles, scanline polygons, thick lines, alpha blending).
- A hand-rolled PNG encoder writes the file with `zlib` + `struct`.
- Text is drawn from an embedded bitmap font atlas: DejaVu glyphs
  rasterized at build time, packed, zlib-compressed and base64-embedded
  in `main.py` as data constants, decoded at runtime with `zlib` only.
