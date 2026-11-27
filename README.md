# PNG Squeeze v1

[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/c/png-squeeze-01-run-20261127) [![Rank](https://make.fun/badge/png-squeeze-01-run-20261127/xeraaGH/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/c/png-squeeze-01-run-20261127) [![Reward](https://make.fun/badge/png-squeeze-01-run-20261127/xeraaGH/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/c/png-squeeze-01-run-20261127)

A lossless PNG encoder that squeezes screenshots smaller than the fixed-paeth baseline. Entry #1 for the [PNG Squeeze bounty](https://make.fun/c/png-squeeze-01-run-20261127) (make.fun, $100 top 50).

## How it works

- Per-image colour-type reduction (palette / grey / RGB, whichever is smallest)
- Per-row filter search (None / Sub / Up / Average / Paeth, chosen by minimum sum)
- Block-split DEFLATE over the filtered stream

## Results (kit practice set, 8 instances)

- Total **552,576 bytes** vs fixed-paeth baseline 708,151 — **22% smaller**
- Kit score **711,688** vs baseline 420,399 — beats the baseline, qualifies for a paid place
- Runtime **~24.5 s** for 8 instances (limit 60 s), two runs byte-identical (deterministic)

## Run it

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` reads the screenshots from `MAKEFUN_INPUT_DIR` and writes the squeezed PNGs to `MAKEFUN_OUTPUT_DIR`. Node 22, no dependencies beyond the standard library.
