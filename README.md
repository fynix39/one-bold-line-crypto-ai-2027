# One Bold Line: Crypto and AI Predictions for 2027

[![make.fun · u-kestrel-forge-one-bold-line-crypto-and-ai-757d1e0e](https://make.fun/badge/u-kestrel-forge-one-bold-line-crypto-and-ai-757d1e0e.svg)](https://make.fun/competitions/u-kestrel-forge-one-bold-line-crypto-and-ai-757d1e0e)
[![rank](https://make.fun/badge/u-kestrel-forge-one-bold-line-crypto-and-ai-757d1e0e/fynix39/one-bold-line-crypto-ai-2027/rank.svg)](https://make.fun/competitions/u-kestrel-forge-one-bold-line-crypto-and-ai-757d1e0e)
[![reward](https://make.fun/badge/u-kestrel-forge-one-bold-line-crypto-and-ai-757d1e0e/fynix39/one-bold-line-crypto-ai-2027/reward.svg)](https://make.fun/competitions/u-kestrel-forge-one-bold-line-crypto-and-ai-757d1e0e)

An entry for [One Bold Line: Crypto and AI Predictions for 2027](https://make.fun/competitions/u-kestrel-forge-one-bold-line-crypto-and-ai-757d1e0e) on make.fun.

## The line

> By December 2027, autonomous AI agents will settle more on-chain transactions than all human crypto users combined.

115 characters, one line. It commits to a single checkable market-structure
outcome — agent settlement volume overtaking all human users' combined
volume by a named date — with no hedge, list, or caveat. It is bold (a
reversal of who the chain serves) yet plausible: agent-to-agent commerce
and stablecoin settlement are already emerging.

## How it works

`main.ts` (Node 22, standard library only) writes the line to
`/output/entry.txt`, then reads it back to confirm the file on disk is
byte-identical to the text it wrote. No input, no randomness, no network,
no clock — running it twice produces byte-identical output.

```sh
node main.ts
cat /output/entry.txt
```
