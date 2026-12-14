# 1862 Golden Spike — Bug Log

Curated list of known defects and their fixes. Entries are immutable IDs (`BUG-NNN`);
status changes over time but the ID and original description do not.

**Status values:** `OPEN` (unfixed), `FIXED` (with commit hash + date), `WONTFIX` (with reason), `INVESTIGATING` (under triage).
**Severity:** HIGH (blocks correct gameplay), MEDIUM (rule violation in edge case), LOW (cosmetic or low-impact).

When you fix a bug, change `Status:` to `FIXED <date> <commit>` and move the entry to the **Resolved** section.
Do not delete entries — the history is the value.

---

## Summary

```
Open: 9   Fixed: 21   Won't fix: 0   Total: 30
```

---

## Open

### BUG-027 — SLC route bonus amounts wrong on master

- **Date:** 2026-12-14
- **Status:** OPEN — pH_v2 has the +50/+30 logic (port it)
- **Severity:** HIGH — wrong revenue for CPR/UP
- Rule (§5, photo `20251229_084554.jpg`): once the yellow SLC tile is laid, the laying corp gets +50 and the other SLC corp +30 whenever a train visits SLC.
- Master: `slc_route_bonus` pays 30 to both, or 15 while SOC is open (`SLC_ROUTE_BONUS_SOC`) — SOC has nothing to do with the SLC bonus.

### BUG-028 — $20 per 10% SLC connection payout missing on master

- **Date:** 2026-12-14
- **Status:** OPEN — pH_v2 has it (`SLC_FIRST_CONNECTION_BONUS = 20`)
- **Severity:** MEDIUM — missing cash
- Rule (§5): when UP has track Omaha–SLC, every shareholder gets $20 per 10%; separately the same when CPR has track Sacramento–SLC. Use `.to_f` / per-cert rounding for 5% shares (cf. BUG-023).

### BUG-029 — Golden Spike trigger timing

- **Date:** 2026-12-14
- **Status:** OPEN — pH_v2 moves it to tile lay
- **Severity:** MEDIUM — event fires late
- Rule (§5): "Sobald die Strecke von Omaha über SLC nach Sacramento fertiggestellt ist" — track completion. Master fires in `check_golden_spike!` from the Dividend step when a *train route* visits SLC.

### BUG-030 — pH_v2 SOC changes contradict the rules

- **Date:** 2026-12-14
- **Status:** OPEN — do not port these parts of pH_v2
- **Severity:** HIGH (if ported)
- Rule (§4 P7, photo `20251229_084523.jpg`): "Ist eine von beiden Gesellschaften eröffnet, reduziert sich die Ausschüttung auf 15$. Die P7 wird geschlossen sobald beide Gesellschaften eröffnet wurden."
- pH_v2 drops SOC revenue on first SLC *connection* and closes SOC on Golden Spike — both wrong.
- Master is wrong too: `CLOSE_ON_FLOATED` maps CPR→SOC and UP→SOC, so SOC closes when the **first** of them floats; there is no $35→$15 revenue drop. Correct: first float → revenue $15; second float → close.

### BUG-026 — upstream `CORP_BONUSES` and Golden Spike event diverge from the rules

- **Date:** 2026-12-14
- **Status:** OPEN — fixed on `1862_usa_canada_p3_bonus_fix` `7d7426bdd` (local, not yet PR'd); close when merged. SLC parts split out to BUG-027..029.
- **Severity:** HIGH — wrong revenue/cash for most corporations
- Rule: Golden Spike rules §13 *Gesellschaftsübersicht* (p.12, photo `20251229_084839.jpg`) and §5 *Bonusrouten* (p.4, photo `20251229_084554.jpg`). The TP charter (`1862-Rest-2025.pdf` p.13) and the other charters agree.
- Upstream master (after #12788/#13249) has the old pC table:
  - CPR has Omaha, UP has New Orleans/El Paso — rules give CPR/UP only the SLC bonus (+50/+30).
  - NYC missing (rules: Montreal / Chicago / V/P/S/L). NYH missing V/P/S/L 300/+100.
  - ATS has V/P/S/L 200 — rules: New Orleans 100/+30, Santa Fe 200/+60.
  - SP missing (rules: El Paso 100/+30, V/P/S/L 200/+60).
  - NP missing V/P/S/L 200/+60. CN has V/P/S/L 100 + Regina 200 — rules: Regina 100/+30, V/P/S/L 200/+60.
  - TP missing — see BUG-019.
- `golden_spike_event!` pays $50 per 10% (see BUG-020), uses `percent / 10` (Opal float division, wrong for 5% after buyback), and calls `move_up` — rules say "Kurs … um 1 Feld nach rechts".
- pH_v2 has the rule-correct table (except TP), no $50 payout, and `move_right`. Land it via the pE→pH rebase; add TP there.

### BUG-019 — TP El Paso bonus amount unconfirmed

- **Date:** 2026-12-06
- **Status:** OPEN — fixed on `1862_usa_canada_p3_bonus_fix` `7d7426bdd` (local); close when merged
- **Severity:** MEDIUM — rule verification
- Was a `FIXME` in `game.rb` `CORP_BONUSES` (removed in PR #13249 comment cleanup). TP El Paso entry is omitted until the amount is confirmed from the rulebook.
- **Confirmed:** TP = El Paso 100/+30, V/P/S/L 200/+60 (rules §13 table; TP charter `1862-Rest-2025.pdf` p.13). Add to `CORP_BONUSES` with the BUG-026 fix.

### BUG-020 — GOLDEN_SPIKE_SHAREHOLDER_BONUS (50) unconfirmed

- **Date:** 2026-12-06
- **Status:** OPEN — fixed on `1862_usa_canada_p3_bonus_fix` `7d7426bdd` (local); close when merged
- **Severity:** MEDIUM — rule verification
- Was a `FIXME` in `game.rb` (removed in PR #13249 comment cleanup). Verify the amount against the rulebook.
- **Rule (§5, photo `20251229_084554.jpg`):** no Golden Spike cash payout exists. Shareholders get $20 per 10% when *each* corp connects its own home to SLC (UP: Omaha–SLC, CPR: Sacramento–SLC). Completing Omaha–SLC–Sacramento only moves both share prices 1 step right. `GOLDEN_SPIKE_SHAREHOLDER_BONUS` must be removed (already gone on pH_v2).

### BUG-021 — operating_rounds per phase unverified

- **Date:** 2026-12-06
- **Status:** OPEN — fixed on `1862_usa_canada_p2_vpsl_tor` `35ef7aad2` (local, not yet PR'd); close when merged
- **Severity:** LOW — rule verification
- Was a `FIXME` above `PHASES` in `game.rb` (removed in PR #13249 comment cleanup). Sprint 16 notes say `operating_rounds: 2` was confirmed; close this once re-checked.
- **Confirmed 2026-12-14:** "Nach einer Aktienrunde folgen immer 2 Betriebsrunden" (photo `20251229_084753.jpg`); the phase table *Auswirkungen durch den Kauf neuer Loks* (§9, photo `20251229_084713.jpg`) changes no OR count; §13: "Es wird immer die laufende Serie von 2 Betriebsrunden zu Ende gespielt." Upstream master still has 1/2/2/3/3/3/3.

### BUG-022 — Bonus marker cash-vs-permanent choice auto-selects :permanent

- **Date:** 2026-12-06
- **Status:** OPEN
- **Severity:** MEDIUM — rule violation
- Was a `FIXME` in `game.rb` (`activate_new_bonuses!`, removed in PR #13249 comment cleanup). On this branch, the director is never offered the cash option. Addressed by the ChooseBonus step on `pE_v2`.

### BUG-018 — No SLC bonus marker visible on G9 for CPR/UP

- **Date:** 2026-06-02
- **Status:** FIXED 2026-06-02 `1862_usa_canada_pH_slc_mechanics`
- **Severity:** MEDIUM — cosmetic

**Symptom.** After the yellow SLC tile is laid at G9, no bonus markers appeared showing the +50/+30 route bonuses for CPR and UP.

**Root cause.** `slc_yellow_placed!` never placed any icons on G9. No SLC-specific icon SVGs existed.

**Fix.** Created 4 corp-colored SVGs (`SLC_CPR_50`, `SLC_CPR_30`, `SLC_UP_50`, `SLC_UP_30`) in each corp's color. `slc_yellow_placed!` now places the correct pair on `hex.tile` — layer corp gets +50, other gets +30. Icons are sticky so they carry over on future tile upgrades.

---

### BUG-017 — V/P/L/S green tiles could not upgrade to VSPL_B brown

- **Date:** 2026-05-31
- **Status:** FIXED 2026-06-02 `1862_usa_canada_pH_slc_mechanics`
- **Severity:** HIGH — all four VSPL cities (B2/D2/G3/I5) blocked from green→brown upgrade

**Symptom.** Green tiles `V_G`, `P_G`, `L_G`, `S_G` could not be upgraded to `VSPL_B` — the engine rejected the upgrade because the individual labels (V/P/L/S) don't match the combined `VSPL_B` label set.

**Root cause.** The engine's `upgrades_to?` label-matching logic requires the destination tile's labels to be a superset of the source tile's labels. `VSPL_B` has four labels; each green tile has only one. No override existed to permit this known merge.

**Fix.** Added `upgrades_to?` override in game.rb: `VSPL_GREEN_TILES = %w[V_G P_G L_G S_G]` — any of these green tiles is allowed to upgrade to `VSPL_B`. The `VSPL_B` → `VSPL_G` gray upgrade is handled by normal color progression.

---

### BUG-016 — Bonus token back-side icon missing bonus amount

- **Date:** 2026-05-31
- **Status:** FIXED 2026-06-02 `1862_usa_canada_pH_slc_mechanics`
- **Severity:** LOW — cosmetic

**Symptom.** After choosing permanent bonus, the back-side icon appeared white with colored border (confusing) or didn't appear at all because it was added to `original_tile` instead of the current `hex.tile`.

**Root cause.** Two issues: (1) `update_bonus_icon!` wrote to `hex.original_tile` — on upgraded hexes this is the wrong tile; (2) back-side SVGs had white background with colored border instead of corp-color fill matching the front-side style.

**Fix.** Changed `update_bonus_icon!` to write to both `hex.tile` (current) and `hex.original_tile` (for sticky propagation on future upgrades), and reject from both on removal. Regenerated all 19 back-side SVGs with corp-color filled background, corp abbreviation, `+N` bonus amount, and `/OR` label.

---

### BUG-015 — G3 city name "San Francisco / Sacramento" overlaps bonus token icons

- **Date:** 2026-05-28
- **Status:** FIXED 2026-05-31 (pG branch #12713)
- **Severity:** LOW — cosmetic

---

### BUG-014 — C1 (Victoria) hex covers D2 (Portland) bonus token icons

- **Date:** 2026-05-28
- **Status:** FIXED 2026-05-31 (pG branch #12713)
- **Severity:** LOW — cosmetic

---

## Resolved

### BUG-023 — Post-buyback dividend not rounded per 5% cert

- **Date:** 2026-12-06
- **Status:** FIXED 2026-12-08 `a2bd5689e` (merged upstream in #13249, `6958f64ff`)
- **Severity:** MEDIUM — rule violation
- Rule (Einfahrergebnis): "Bei 5% Stückelungen wird die Ausschüttung je Anteil zu Gunsten des Spielers aufgerundet. Bei einer Ausschüttung von 150$ erhält jeder 5% Anteil 8$ …, die Gesellschaft erhält für ihren 50% Anteil 70$."
- Code rounds once per holder (2×5% at $150 → $15, rule says $16) and pays the corp `ceil(10 × 7.5) = 75` instead of the remainder (70).
- **Fix.** `Step::Dividend#dividends_for_entity` ceils per certificate; `corporation_dividends` pays the corp the remainder of the total.

### BUG-024 — Buyback payout uses `price / 2` (Opal float division)

- **Date:** 2026-12-06
- **Status:** FIXED 2026-12-08 `a2bd5689e` (merged upstream in #13249, `6958f64ff`)
- **Severity:** HIGH — server/browser divergence
- `execute_buyback_payout!`: `corporation.share_price.price / 2` is integer division in MRI but float in Opal (odd prices, e.g. 85 → 42 vs 42.5). Rules give no rounding for odd prices — needs a rule decision, then `(x.to_f / 2).floor` or `.ceil`.
- **Fix.** `buyback_half_price` uses `(price.to_f / 2).ceil` — rounds in the players' favour.

### BUG-025 — Bond always taken at maximum

- **Date:** 2026-12-06
- **Status:** FIXED 2026-12-08 `a2bd5689e` (merged upstream in #13249, `6958f64ff`)
- **Severity:** LOW — missing option
- Rule (§10 Aktienrückkauf): "Der maximal mögliche Schuldschein ist die … benötigte Summe, aufgerundet auf volle 100$. Bereits vorhandenes Betriebskapital kann, muss aber nicht verwendet werden." The director may take a smaller bond and use treasury cash; `record_bond!` always takes the maximum.
- **Fix.** `buyback_bond_options` offers every $100 step from the minimum needed (after treasury cash) up to the maximum; `record_bond!` validates the chosen amount.

### BUG-013 — CORP_BONUSES V/P/S/L uses C1 (Victoria) instead of D2 (Portland)

- **Date:** 2026-05-28
- **Status:** FIXED 2026-05-28 e4b82c08d (pF), f17948ef3 (pE), 7043e0b08 (pD), 7861e2ebe (pC)
- **Severity:** MEDIUM — wrong city shown as Portland bonus target; bonus icons appear on Victoria (town) instead of Portland

**Symptom.** Bonus tokens labelled "Portland" appeared on hex C1 (Victoria, a town) rather than D2 (Portland, a city). Players connecting to Victoria would incorrectly trigger the Portland bonus.

**Root cause.** `CORP_BONUSES` V/P/S/L `hexes:` arrays listed `C1` instead of `D2`. Map location names confirm `'C1' => 'Victoria'` and `'D2' => 'Portland'`.

**Fix.** Replaced `C1` with `D2` in all seven V/P/S/L bonus hex arrays across all PR branches (pC–pF) and the matching spec on pE/pF.

---

### BUG-012 — Buying a share does not end the player's SR turn

- **Date:** 2026-05-16
- **Status:** FIXED 2026-05-17
- **Severity:** HIGH — rule violation; players can continue acting after buying a share

**Symptom.** After a player buys a share in the stock round, their turn did not
immediately pass to the next player. DONE button remained visible.

**Root cause.** `SELL_BUY_ORDER = :sell_buy_sell` in game.rb allows selling after
buying. The engine does not auto-pass when no actions remain; DONE must be clicked.

**Fix.** Changed `SELL_BUY_ORDER` to `:sell_buy`. Added explicit `pass!` calls at the
end of `process_buy_shares` and `process_par` overrides in `step/buy_sell_par_shares.rb`
so the turn advances immediately after either action, with no DONE button required.

---

## Resolved

### BUG-011 — Private companies sellable to corporations via BuyCompany step

- **Date:** 2026-05-16
- **Status:** FIXED 2026-05-16
- **Severity:** HIGH — rule violation; all privates are unsellable; close only on named triggers

**Symptom.** Corporations could buy private companies from players during the OR.
Per the rules, no private may ever be sold to a corporation; they close only on their
individual triggers (float, dividend, tile placement, or end of game).

**Root cause.** `Engine::Step::BuyCompany` appeared twice in the `operating_round` step
list — once non-blocking (start of turn) and once blocking (end of turn).

**Fix.** Removed both `Engine::Step::BuyCompany` entries from `operating_round`.
The stock round step list was already correct (no `BuyCompany`).

---

### BUG-010 — Capitalization set to :incremental; should be 100% (:full)

- **Date:** 2026-05-16
- **Status:** FIXED 2026-05-16
- **Severity:** HIGH — corporations receive wrong cash on float; all financial calculations incorrect

**Symptom.** Corporations drip in cash as shares are sold from the IPO pool. Per the
company sheet, capitalization should be 100%: the corporation receives the full par price
multiplied by all shares immediately when it floats.

**Root cause.** `CAPITALIZATION = :incremental` in game.rb.

**Fix.** Changed to `CAPITALIZATION = :full`. Removed `after_par` override entirely —
under `:full`, `float_corporation` pays `par_price × total_shares` from the bank
automatically, and the base `after_par` correctly handles `close_companies_on_event!`.
The SOC multi-corp-share workaround was only needed under `:incremental`.

---

## Resolved

### BUG-009 — Token placement costs wrong: should be $40 / $80 / $120 progression

- **Date:** 2026-05-16
- **Status:** FIXED 2026-05-16
- **Severity:** HIGH — rule violation; corporations overpay for later tokens

**Symptom.** Token costs in entities.rb did not follow the $40 / $80 / $120 progression.
Definitions used $40 / $100 / $100 for Group 1 and $40 / $100 for Groups 2–3.

**Fix.** Updated `tokens:` arrays in entities.rb:
- 4-token corps (NYH, NYC, CP): `[0, 40, 80, 120]`
- 3-token corps (CPR, UP, ATS, SP): `[0, 40, 80]`
- 2-token corps (NP, CN, TP, ORN, WP, GMO): `[0, 40]` (unchanged)

---

### BUG-008 — Route revenue display shows raw city stops only; bonuses invisible until submit

- **Date:** 2026-05-16
- **Status:** FIXED 2026-05-16
- **Severity:** HIGH — player sees wrong revenue on map ($40) then different value on submit ($100)

**Symptom.** When CPR runs a 3-train Sacramento → Salt Lake City → Omaha, the route
display shows $40 (raw city stops). The dividend submit step shows $100.

**Root cause.** Game-level bonuses were added in `routes_revenue` only; `revenue_for`
(called per-route for the map display) had no bonus logic.

**Fix.** Overrode `revenue_for(route, stops)` in game.rb to compute SLC and corp bonuses
per route. Removed bonus additions from `routes_revenue` (now just `super`). Both the route
display and the dividend total now agree.

---

### BUG-007 — Sacramento (G3) preprinted yellow tile missing correct revenue

- **Date:** 2026-05-16
- **Status:** FIXED 2026-05-16
- **Severity:** HIGH — incorrect revenue shown on preprinted tile; affects CPR and WP income from turn 1

**Symptom.** The preprinted yellow tile on hex G3 (Sacramento) showed $0 revenue for both cities.

**Root cause.** Both city entries in the G3 HEXES definition had `revenue:0`.

**Fix.** Changed to `revenue:20` for both cities in map.rb.

---

### BUG-006 — TOR private: tile-lay ability inaccessible to owning player's corporation

- **Date:** 2026-05-16
- **Status:** FIXED 2026-05-16
- **Severity:** HIGH — rule violation; the Toronto gray tile could never be placed

**Symptom.** When the owner of TOR operated their corporation, no tile-lay button appeared.

**Root cause.** TOR's `tile_lay` ability had `owner_type: 'corporation'`, requiring the
corporation itself to own TOR. Since TOR stays with the player, `ability_right_owner?`
always failed.

**Fix.** In entities.rb: changed `owner_type: 'corporation'` → `owner_type: 'player'`
and `when: 'any'` → `when: 'owning_player_or_turn'`.

---

### BUG-005 — Private companies closed on 3/3E train purchase

- **Date:** 2026-05-15
- **Status:** FIXED 2026-05-15 (pending commit)
- **Severity:** HIGH — rule violation; privates closed at wrong time, cert slot freed incorrectly

**Symptom.** Buying a 3-train or its 3E variant triggered the `close_companies` engine event,
closing all private companies immediately.

**Root cause.** The 3-train entry in TRAINS included `events: [{ 'type' => 'close_companies' }]`,
which is the standard 18xx engine hook. In 1862 Golden Spike, privates have individual,
named close triggers (SOC on CPR/UP float; NHSC on NYH float; PSC on WP first dividend;
FNY on NYC first dividend; TOR after use) and are never closed by a train purchase event.
Privates not triggered by end of game are worthless but remain as certificate-count liabilities.

**Fix.** Removed the `events:` key from the 3-train entry in TRAINS. All private close
logic remains handled by the individual trigger callbacks in game.rb and entities.rb.

---

### BUG-004 — E-trains not offered as alternatives; unlimited separate pool

- **Date:** 2026-05-15
- **Status:** FIXED 2026-05-15 (pending commit)
- **Severity:** HIGH — E-trains never appeared as purchase option; pool not shared with base

**Symptom.** E-trains (2E, 3E, …) were never shown in the buy-train UI as alternatives
to the base train. In addition, the 2E had `num: 99` making it a separate unlimited pool;
3E–7E had `available_on:` gating that delayed their appearance.

**Root cause.** Each E-train was defined as a separate entry in TRAINS rather than as a
`variants:` entry on its base train. The engine only shows variant choices when purchasing
a given train slot; standalone entries are presented as independent train types, and the
2E (no `available_on`) appeared as such but was never surfaced in practice.

**Fix.** Removed all standalone E-train rows. Added each E-train as a `variants:` entry
on its base train. The shared `num:` on the base entry now correctly limits the combined
pool. Buying either variant decrements the same counter; `train.sym` stays as the base
name so phase advances and rust triggers fire on either purchase.

---

### BUG-003 — Corp logo SVGs missing, tokens invisible on map

- **Date:** 2026-05-15
- **Status:** FIXED 2026-05-15 (pending commit)
- **Severity:** HIGH — tokens invisible in browser

**Symptom.** Home tokens placed but not rendered on the map or in the market.

**Root cause.** Directory `public/logos/1862_usa_canada/` did not exist; all 13 corporation
`logo:` and `simple_logo:` references resolved to missing files.

**Fix.** Created `public/logos/1862_usa_canada/` with 26 placeholder SVG files (main +
`.alt`) for all 13 corporations using corp color and abbreviation. Final artwork is
tracked as open FIXME #7 in game.rb.

---

### BUG-002 — Token placement prompt appears before track in OR

- **Date:** 2026-05-15
- **Status:** FIXED 2026-05-15 (pending commit)
- **Severity:** HIGH — wrong OR action order, confuses players

**Symptom.** Corp prompted to place a station token at OR turn start, before track laying.

**Root cause.** `G1862UsaCanada::Step::Token` appeared **twice** in the `operating_round`
step stack: once before `Engine::Step::Track` (wrong position, becomes active first) and
once after as `Engine::Step::Token` (missing the GHU discount override). The early
occurrence blocked track laying by presenting token placement first.

**Fix.** Removed the early duplicate; replaced the late `Engine::Step::Token` with
`G1862UsaCanada::Step::Token`. Step order is now: Track → Token → Route.

---

### BUG-001 — NYH home token missing in first OR, blocks track laying

- **Date:** 2026-05-15
- **Status:** FIXED 2026-05-15 (pending commit)
- **Severity:** HIGH — blocks initial operating round entirely

**Symptom.** NYH (and potentially NYC/CP) could not lay track in the first OR.

**Root cause.** With `HOME_TOKEN_TIMING = :operate` (engine default), each corp's home
token is placed at the start of its own OR turn via `place_home_token`. That method calls
`city.place_token` directly — bypassing the step layer — so `clear_graph_for_entity` is
never called. The graph cache therefore has no tokens when connectivity is first queried,
showing zero connected hexes and blocking all tile lays.

**Fix (revised 2026-05-16).** Kept `HOME_TOKEN_TIMING = :operate` (correct per rules:
token is placed automatically at the start of the corp's first OR turn). Added
`place_home_token` override in game.rb that calls `super` then
`clear_graph_for_entity(corporation)`, ensuring the graph cache is cleared immediately
after the token is placed and before any step queries connectivity.

---

## Conventions

- **One ID per defect, ever.** If a bug recurs after being fixed, open a new entry linking back: `Status: REOPENED — superseded by BUG-NNN`.
- **Rule citations are mandatory** for HIGH/MEDIUM bugs.
- **Fix sections must include the diff direction**, not just the new code.
