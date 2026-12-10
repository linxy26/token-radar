# Token Radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/linxy26/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/linxy26/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A token launch radar: it reads a sealed DefiLlama snapshot of 758 protocols, finds the ones
that record no token, and ranks them by what their launch would be worth. The watchlist (40
protocols with at least $50M of TVL and no token on record) is the floor; the early radar adds
every other rankable pre-token protocol below that floor, so the board finds launches the floor
leaves out. Live-token protocols are set aside with their market caps, and their market-cap / TVL
ratios are the comparables the model prices the board with.

Implied value is a model, not a promise and not a prediction that a token will be issued:

```
implied = round(tvl_usd x comparable x growth x maturity x chains)
```

- **comparable**: the median market-cap / TVL of the live-token protocols in the same category
  (at least 3 of them, else the global median), clamped to 0.08–0.80
- **growth**: 1 + clamp(change_7d, -60, 120) / 100 x 0.5
- **maturity**: 0.6 + min(age_days, 1095) / 1095 x 0.4 (age unknown: 365 days)
- **chains**: 1 + 0.04 per extra chain, at most 1.20

No protocol name is special-cased: one function scores every row. Each row carries a farm plan
with concrete steps, costs and times, derived from the protocol's category, chains, TVL and age.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>
```

`main.ts` (Node 22, standard library only) reads the snapshot, writes `board.json`,
`data.js`, `dashboard/` and `screenshots/` to the output directory, and writes
`dossier.json` with the vendored make.fun library. Run it twice: both runs write the
same bytes. The dashboard is a static page with no network: open `out/dashboard/index.html`
in a browser. It is searchable and filterable by category and chain, sortable by rank, TVL,
growth, age and implied value, with a detail view for every protocol.

## Files

- `main.ts` — the program: snapshot in, board and dashboard out
- `lib/model.ts` — the value model, the farm plans and the board validation
- `vendor/makefun-board.ts` — make.fun's dossier library, copied from the bounty kit
- `dashboard/` — the static page: `index.html`, `app.css`, `app.js`
- `screenshots/` — the board, a protocol detail view and a filtered view
- `input/` is not shipped: the grader mounts the sealed snapshot at `/input/snapshot.json`

---

<sub>Entered on [make.fun](https://make.fun/?ref=linxy26&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
