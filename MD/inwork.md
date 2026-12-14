# 1862 Golden Spike — In Work

Items currently in flight: `[~]` in development · `[t]` implemented, testing in progress · `[>]` all tests passed, needs PR.

Move items here from `MD/todo.md` at session start. Move to `MD/done.md` when complete + PR merged.

Layers: L1 constants · L2 Game::Base override · L3 new Step/Round file
Branch tag: backtick-wrapped branch name at end of each item line; `?` = branch not yet recorded

---

## PR Chain — Current State (2026-12-14)

One PR open at a time (maintainer rule) — wait for merge before opening the next.
`origin` = fork (neutronc), `upstream` = tobymao. Branch new work from `upstream/master`.

| PR | Branch | Content | Status |
|----|--------|---------|--------|
| #12622 | `p01_data` | Data skeleton | ✅ merged |
| #12643 | `p02_group_unlock` | Corp group unlock | ✅ merged |
| #12696 | `pA_game_fixes` | Game fixes + phase-gated tile-lay budget | ✅ merged |
| #12736 | `pB_sr_mechanics_v2` | GHU discount, NYH par lock, close triggers | ✅ merged 2026-06-28 |
| #12742 | `p_icons` | Bonus marker + SLC SVG icons | ✅ merged 2026-06-06 |
| #12788 | `pC_v2` | Bonus markers, SLC bonus, Golden Spike, tile-lay budget | ✅ merged 2026-11-24 |
| #12789 / #13227 | `pD_v2` | Bond state + impassable borders | ❌ closed — bond content superseded by #13249 |
| #13230 | `layer0_fixes` | Map data corrections + game metadata | ✅ merged 2026-11-27 |
| #13249 | `p1_bond_buyback` | Bond (Schuldschein) + stock buyback (incl. `a2bd5689e`) | ✅ merged 2026-12-08 |
| — | `p3_bonus_fix` | CORP_BONUSES per rules §13 (+NYC/SP/TP, −CPR/UP), Golden Spike: move right, no $50 payout — BUG-019/020/026 | `[>]` local `7d7426bdd` (+88/−25), 118 specs green, rubocop clean — **next PR** (not pushed) |
| — | `p2_vpsl_tor` | VSPL green→brown merge, TOR special tile, status_str + group label, 2 ORs every phase | 🟢 local `35ef7aad2` (fork still has `bcced4301`) — PR after p3; rebase on p3 first |
| — | `pE_v2` | Connection bonus choice (ChooseBonus) + icon display | ⚠️ stale: 657 behind upstream — rebase, check overlap |
| — | `pF_v2` | Bond buyback, sell movement, monopoly fee | ⚠️ stale; likely partly/wholly redundant after #13249 — audit |
| — | `pG_v2` | VPSL icon placement, TP bonuses, operating rounds | ⚠️ stale (stacked on pF_v2) |
| — | `pH_v2` | SLC/Golden Spike overhaul, BUG-016/017/018, share_flags | ⚠️ stale (stacked on pG_v2); **SOC changes contradict rules §4** — see BUG-027..030 before porting |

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

⚠️ 2026-12-14 rules check (Golden Spike rules §4 P7, §5): SOC revenue drops to $15 when CPR **or UP floats** and SOC closes when **both have floated** — not on SLC connection / Golden Spike. The two SOC bullets above are wrong — and master is wrong too (closes SOC on the *first* float, no $15 drop). The +50/+30 SLC bonus, per-corp $20/10% payout and tile-lay trigger bullets match the rules. See BUG-027..030.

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
