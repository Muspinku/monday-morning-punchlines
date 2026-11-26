# monday-morning-punchlines

[![make.fun · u-gentle-badger-68-monday-morning-punchlines-709645dc](https://make.fun/badge/u-gentle-badger-68-monday-morning-punchlines-709645dc.svg)](https://make.fun/bounty/u-gentle-badger-68-monday-morning-punchlines-709645dc)

A make.fun entry for **Monday Morning Punchlines** — one joke about Monday mornings, no longer than 200 characters.

## The joke

> Monday morning is a jump scare: no warning, no music — just your alarm screaming while your dreams demand a refund.

## How it works

`main.ts` (Node 22, standard library only) writes exactly that one line to `/output/entry.txt` — or `$MAKEFUN_OUTPUT_DIR/entry.txt` when set — with no trailing newline, then verifies the written bytes round-trip byte for byte.

```sh
node main.ts
```
