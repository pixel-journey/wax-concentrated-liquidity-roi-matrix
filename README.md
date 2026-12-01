# Fees minus a price move

**Trust label:** `educational-reference`  
**Catalog:** `wax-ecosystem-blueprint-catalog` (private index; not this public course)

Caller-supplied fees minus full-range IL. Not a forecast and not historical volume.

The August 2026 README described live Alcor depth, a vesting NFT, or a forecast. This tree does not do those things.

## What is true (executed)

| Rule | Result |
| --- | --- |
| `netOfFees("10.00000000 WAX", 300, 4, 1)` | IL **−2000** bps, net **−1.70000000 WAX** |
| `netOfFees(..., 300, 1, 1)` | IL **0**, net **0.30000000 WAX** |
| `compareNets` of those two | delta **−2.00000000 WAX** (4× trails 1×) |
| capital `"10 WAX"` | refused (needs 8 decimals) |

## What is actually in the repo

| Piece | Role |
| --- | --- |
| `src/roi.ts` | `netOfFees`, **`compareNets`** |
| `src/roi.test.ts` | The claims above |
| `src/usecases.ts` | HTTP requests, built and not sent. No transaction is invented |
| `src/Demo.tsx` | Offline page |

The course is [EDUCATION.md](EDUCATION.md). `npm test` runs the rules. `npm run dev` opens the page.

## Related

- [full-range IL](https://github.com/pixel-journey/wax-lp-impermanent-loss-heat-map) — the same integer formula, without the fee subtraction
- [band width](https://github.com/pixel-journey/wax-alcor-v2-range-optimizer) — not this loss
- [alcor-exchange](https://github.com/alcor-exchange)

Do not describe this page as an Alcor position, a live swap, or concentrated-liquidity IL.

## Queries and unsigned transactions

`src/api.ts` builds nodeos and Hyperion requests. The Alcor URL is `GET https://wax.alcor.exchange/api/markets`, the market list, not a depth or volume feed. `executed` is false. This repo did not call any host.
