# 1862 Golden Spike — Todo (Backlog)

All items not yet started. Pull into `MD/inwork.md` at session start.
Completed items → `MD/done.md`.

Layers: L1 constants · L2 Game::Base override · L3 new Step/Round file

---

## Open Bugs (to fix)

- [x] **BUG-012** — `SELL_BUY_ORDER` fixed; `:sell_buy` set in pA branch (spec confirms)

---

## Open FIXMEs (priority order)

- [x] **Map verification** — hex coordinates confirmed against physical rulebook 2026-05-16; remaining open: TP El Paso bonus amount, Golden Spike bonus amount (Sprint 17), and visual connection bonus display (Sprint 12)
- [x] **Toronto hex** — `TOR` tile ID confirmed in entities.rb
- [x] **Corporation home hexes** — all coordinates confirmed against physical rulebook
- [ ] **`StockBuyback` step** — share-halving / 50% buyback action (phase 3+); referenced in `game.rb` OR step list as FIXME; file does not exist yet **[L3]** *(Sprint 19)*
- [x] **Rust triggers** — confirmed: `rusts_on: '6'` for 3/3E correct; 6/6E never rust (pG)
- [x] **Operating rounds per phase** — confirmed 2 ORs all phases; fixed in pG
- [ ] **Corporation logos** — 13 corps need logo SVG assets **[asset]**
- [ ] **Implement special tiles and rework tile manifest** **[L1]**
- [ ] **Bond issue UI step** — `issue_bond!` exists but no step triggers it; director has no way to issue a bond **[L3]** *(Sprint 16)*
- [x] **Game-end bond liability** — implemented in pD branch (`apply_bond_penalties!`)
- [x] **Monopoly fee** — implemented in pF branch

---

## Sprints Done

| Sprint | Deliverable | Status |
|--------|-------------|--------|
| 1–4    | Stock market, map skeleton, entities, share-structure fixes | Done |
| 5      | Dividend step + private close triggers (PSC/FNY) | Done |
| 6      | Bond (Schuldschein): issue, repay, director-sell block | Done |
| 7      | E-trains, tile-lay "2 yellow OR 1 upgrade", phase fixes | Done |
| 8      | GHU token discount, CompanyPendingPar, NHSC par lock | Done |
| 9      | Bonus markers (Bonusplättchen): state, revenue, activation | Done |
| 10     | SLC transcontinental bonus + Golden Spike event | Done |
