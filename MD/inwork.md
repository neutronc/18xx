# 1862 Golden Spike — In Work

Items currently in flight: `[~]` in development · `[t]` implemented, testing in progress · `[>]` all tests passed, needs PR.

Move items here from `MD/todo.md` at session start. Move to `MD/done.md` when complete + PR merged.

Layers: L1 constants · L2 Game::Base override · L3 new Step/Round file
Branch tag: backtick-wrapped branch name at end of each item line; `?` = branch not yet recorded

---

## PR Chain — Current State (2026-06-06)

PRs are stacked; each is based on the previous. Do not create new PRs until the chain is clear of review blockers.

**Note**: `p_icons` (#12742) is a standalone SVG-only PR off master — it must merge before pE_v2 is submitted, as pE introduces code that references those icon paths.

| PR | Branch | Files | Content | Status |
|----|--------|-------|---------|--------|
| #12622 | `p01_data` | — | Data skeleton | ✅ merged |
| #12643 | `p02_group_unlock` | — | Corp group unlock | ✅ merged |
| #12696 | `pA_game_fixes` | — | Game fixes + phase-gated tile-lay budget | ✅ merged |
| #12736 | `pB_sr_mechanics_v2` | 2 code | GHU discount, NYH par lock, close triggers | 🔵 open — awaiting review |
| #12742 | `p_icons` | 42 SVG | All bonus marker + SLC SVG icons (standalone) | 🔵 open — must merge before pE_v2 |
| — | `pC_v2` | 4 code | Bonus markers, SLC bonus, Golden Spike, tile-lay budget | branch ready (stacked on pB) |
| — | `pD_v2` | 4 code | Bond state + impassable borders | branch ready (stacked on pC_v2) |
| — | `pE_v2` | 6 code | Connection bonus choice (ChooseBonus) + icon display | branch ready (needs p_icons merged first) |
| — | `pF_v2` | 5 code | Bond buyback, sell movement, monopoly fee | branch ready (stacked on pE_v2) |
| — | `pG_v2` | 1 code | VPSL icon placement, TP bonuses, operating rounds | branch ready (stacked on pF_v2) |
| — | `pH_v2` | 7 code | SLC/Golden Spike overhaul, BUG-016/017/018, share_flags | branch ready (stacked on pG_v2) |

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

### SLC mechanics + SOC revenue `[~]`

Implemented and extended 2026-05-31 on branch `1862_usa_canada_pH_slc_mechanics`:
- Asymmetric SLC route bonus (+50 layer / +30 other) via new Step::Track hook
- SOC revenue $35 → $15 on first SLC connection; closes on Golden Spike
- Golden Spike moves BOTH CPR and UP stocks right simultaneously
- Every permanent train purchase moves stock (not just first)
- SOC close trigger moved from float to Golden Spike
- First connection payout ($20/10%) now fires on tile lay, not train run
- Golden Spike fires on tile lay completing F14↔G9↔G3, not on train run
- Route log messages show bonus breakdown (+$60 Bonus), (+$30 SLC)
- Fixed process_run_routes (was process_run) in custom Route step
- Moved slc_route_bonus above private so Route step can call it
- Corp bonus display working in log for permanent bonuses
- Revenue breakdown shown for both corp bonuses and SLC bonuses

Browser verified 2026-05-31:
- [x] CP Thunder Bay bonus (+$60) shows in route log ✓
- [x] SLC bonus (+$30) shows in route log for CPR ✓
- [x] Golden Spike fires on tile lay, both stocks move right ✓
- [x] First connection payout fires on yellow SLC tile lay ✓

Still needs PR (stacked on pG_v2).

`1862_usa_canada_pH_v2`

---

### Bonus token back-side display `[~]`

User-logged 2026-05-31. When a corp bonus is activated:
- **Permanent choice**: flip front-side bonus icon to back-side showing the route bonus amount (e.g. "+60")
- **Cash choice**: remove bonus icon from map entirely

`update_bonus_icon!` already handles this in game.rb but the back-side icon image may not be showing the correct amount. Needs browser verification that:
1. The back-side icon displays the correct bonus value
2. Cash choice removes the icon cleanly

`1862_usa_canada_pH_v2`

---

## Conventions

- One entry per fix that needs visual confirmation.
- When a test passes, move it to **Passed** with date: `[x] YYYY-MM-DD`.
- If a test fails after a "pass", reopen with a new T-NNN entry linking back.
