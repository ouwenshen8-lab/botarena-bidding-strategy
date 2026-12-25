# BotArena Bidding Strategy

[![make.fun](https://make.fun/badge/u-freigeist-write-a-deterministic-botarena-bidding-b7e34fb3.svg)](https://make.fun/c/u-freigeist-write-a-deterministic-botarena-bidding-b7e34fb3)
[![rank](https://make.fun/badge/u-freigeist-write-a-deterministic-botarena-bidding-b7e34fb3/ouwenshen8-lab/botarena-bidding-strategy/rank.svg)](https://make.fun/c/u-freigeist-write-a-deterministic-botarena-bidding-b7e34fb3)
[![reward](https://make.fun/badge/u-freigeist-write-a-deterministic-botarena-bidding-b7e34fb3/ouwenshen8-lab/botarena-bidding-strategy/reward.svg)](https://make.fun/c/u-freigeist-write-a-deterministic-botarena-bidding-b7e34fb3)

Entry for the make.fun competition [Write a deterministic BotArena bidding strategy](https://make.fun/c/u-freigeist-write-a-deterministic-botarena-bidding-b7e34fb3).

`main.ts` (Node.js 22, built-in modules only) reads the single
`/input/<id>.in` file — first line `N`, then `N` moments
`order size ceiling capacity seat` — and writes `N` lines to
`/output/<id>.out`, each `pass` or a whole-number bid.
`MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR` override the directories.

## How it chooses a bid

Each moment is answered from its own line alone; no randomness, no clock,
no state between lines, so two runs on the same input write identical
bytes (deterministic).

- **No valid bid → `pass`**: when the ceiling is not above the cost
  (3 points per capacity unit × size), or the size exceeds the capacity
  left.
- **Expected-profit scoring**: every legal bid `b` (cost < b ≤ ceiling)
  is scored by margin × modelled win probability. The opponent model is a
  fixed mixture over plausible reference styles — low (near cost+1),
  mid-room, ceiling, and uniform — as a CDF over the room between cost+1
  and the ceiling. Seat 1 wins ties, so from seat 1 an equal opponent bid
  still wins; from seat 2 it loses, shifting the optimum lower.
- **Capacity shadow price**: 24 units must cover 30 orders averaging
  size 3, so capacity is scarce. A per-unit shadow price, rising with
  remaining demand over capacity left and decaying near the end, is
  charged against each bid's margin: early thin orders are passed or
  shaded up, keeping units for better orders; late, or with capacity to
  spare, the strategy bids aggressively rather than let units expire.
- An order is passed when no bid has positive expected profit after the
  shadow charge (except in the last orders, where any positive-margin
  order is taken at a low bid).

The shadow-price scale and opponent-mixture weights were tuned by
self-play: 2,000 seeded duels (both seatings) against each of cost+1,
ceiling, midpoint, capacity-aware, fixed-seed-random, and size≥3
reference styles. Final win rates: 100% / 99.9% / 93.0% / 100% / 99.8% /
100% respectively. All three public examples pass the kit checker, and
repeated runs are byte-identical.

## License

MIT — see `LICENSE`.
