# 1862 Golden Spike — In Work

Items currently in flight: `[~]` in development · `[t]` implemented, testing in progress · `[>]` all tests passed, needs PR.

Move items here from `MD/todo.md` at session start. Move to `MD/done.md` when complete + PR merged.

Layers: L1 constants · L2 Game::Base override · L3 new Step/Round file
Branch tag: backtick-wrapped branch name at end of each item line; `?` = branch not yet recorded

---

## PR Chain — Open PRs (submitted 2026-05-27)

PRs are stacked; each is based on the previous. Do not create new PRs until the chain is clear of review blockers.

| PR | Branch | Content | Reviews |
|----|--------|---------|---------|
| #12643 | `1862_usa_canada_p02_group_unlock` | Corp group unlock | Approved (perwestling); 3 ollybh suggestions addressed ✓ |
| #12696 | `1862_usa_canada_pA_game_fixes` | Game fixes + phase-gated tile-lay budget | None |
| #12697 | `1862_usa_canada_pB_sr_mechanics` | GHU discount, NYH par lock, close triggers | None |
| #12698 | `1862_usa_canada_pC_revenue` | Bonus markers + SLC transcontinental + Golden Spike | None |
| #12699 | `1862_usa_canada_pD_bond_state` | Bond state + cert transformation | None |
| #12700 | `1862_usa_canada_pE_bonus_mechanics` | Connection bonus mechanics, map badges, bonus choice | None |
| #12701 | `1862_usa_canada_pF_bond_buyback` | Stock buyback + bond repayment + monopoly fee + sell movement | None |
| #12713 | `1862_usa_canada_pG_gs_branch_port` | TOR tile overrides + status_str | None |

**pF also covers:** monopoly fee (>60% threshold restored) and sell movement (skip <10% sales, down_per_10 once). Sprint 15 and Sprint 17 are implemented here.

---

## Open Items — Not Yet in Any PR

### Bond + Buyback remainders (Sprint 14)

- [ ] Implement end-game forced share sale without share price drop **[L2]** `?`
- [ ] Browser-test: game ends with bond outstanding → director score reduced **[browser]** `?`

### BUG-014 — VPSL icon placement (resolved in pG #12713)

- **BUG-014 FIXED**: Split 6 VPSL icons into two groups of 3 using \`loc:'3.5'\`/\`'4.5'\` on B2/D2/G3/I5 — icons now on right side of each hex, clear of C1 and city labels. Browser verified ✓

### Rules verification (Sprint 16) — resolved in pG (#12713)

- [x] `SLC_FIRST_CONNECTION_BONUS = 20` ✓ (was already correct in pG)
- [x] TP/ORN/GMO confirmed no bonus targets — TP entry removed from `CORP_BONUSES`
- [x] `operating_rounds: 2` for all phases ✓
- [x] `rusts_on: '6'` for 3/3E correct; 6/6E never rust ✓

### SLC mechanics + SOC revenue `[t]`

Five rule fixes implemented 2026-05-31 on branch `1862_usa_canada_pH_slc_mechanics`:
- Asymmetric SLC route bonus (+50 layer / +30 other) via new Step::Track hook
- SOC revenue $35 → $15 on first SLC connection; closes on Golden Spike
- Golden Spike moves BOTH CPR and UP stocks right simultaneously
- Every permanent train purchase moves stock (not just first)
- SOC close trigger moved from float to Golden Spike

All 6 IRB scenarios passed. Browser test pending:
- [ ] Lay yellow tile at G9 as UP → log shows bonus split; UP earns +50, CPR earns +30

`1862_usa_canada_pH_slc_mechanics`

---

## Conventions

- One entry per fix that needs visual confirmation.
- When a test passes, move it to **Passed** with date: `[x] YYYY-MM-DD`.
- If a test fails after a "pass", reopen with a new T-NNN entry linking back.
