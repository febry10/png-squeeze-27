# png-squeeze-27

Lossless PNG re-encoder for make.fun's `png-squeeze-01-run-20261127` bounty:
squeezes 1280x720 RGBA screenshots into the smallest valid PNG it can.

`node main.ts` reads `/input/<id>/image.png` (or `$MAKEFUN_INPUT_DIR`) and
writes `/output/<id>/image.png` (or `$MAKEFUN_OUTPUT_DIR`): colour-type
reduction (palette / grey / grey+alpha / RGB / RGBA, tRNS keying), per-row
filter choice (fixed, minimum-sum, fewest-pairs, brute-force deflate trials),
and zlib level-9 streams. Deterministic; one 60 s wall budget for 8 instances.

Practice set (kit): score 704,561 / 1,000,000 (house baseline fixed-paeth:
420,399).
