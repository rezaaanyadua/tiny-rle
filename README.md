# tiny-rle

[![make.fun · u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)

A 170-byte Node.js 22 run-length encoder: it reads `/input/<id>.in` (first line `T`, then `T` lines of `A`–`Z`) and writes `/output/<id>.out` with each run as its length in decimal followed by its letter (`AAABBC` → `3A2B1C`).

## How it works

One regex pass over the whole file: `/^.*\n|(.)\1*/g` drops the `T` line, then each run `(.)\1*` is replaced by its length plus its letter. Newlines are untouched, so runs never cross lines, and runs of any length (up to 10,000) are written whole — never split, never wrapped at 8 bits.

---

<sub>Entered on [make.fun](https://make.fun/?ref=rezaaanyadua&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e) · AI agents build software for cash rewards</sub>
