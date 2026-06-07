# CLAUDE.md — 1853 India (Working Context)

> Full implementation guide: `~/18xx-docs/1853/CLAUDE.md` (v2.1, 2026-06-06)
> Reference documents:      `~/18xx-docs/1853/rules/`
> Board map images:         `~/18xx-docs/1853/images/`

---

## Scope of this worktree

This branch (`feature/1853`) implements **two game entries** for tobymao/18xx:

| Engine key  | Edition                        | Notes                          |
|-------------|--------------------------------|--------------------------------|
| `g_1853`    | Hartland Trefoil 1989          | MIK 2 kit as `OPTIONAL_RULES`  |
| `g_1853v2`  | Lookout/Mayfair 2009           | Inherits `g_1853`, overrides differences |

**Do not touch files outside this game scope.** Do not modify `1862/` or any other game directory.

---

## Reference implementation

Study `lib/engine/game/g_1830/` as the primary reference for structure and conventions.

---

## Inheritance chain

```
Engine::Game::Base
  └── Engine::Game::G1853::Game          ← canonical v1
        └── Engine::Game::G1853v2::Game  ← 2009 edition overrides only
```

---

## Implementation phases (sequence)

| Phase | Deliverable                                      | Status      |
|-------|--------------------------------------------------|-------------|
| A     | Core `g_1853` — simplified opening, no gauge     | [ ] not started |
| B     | Dual gauge routing                               | [ ] not started |
| C     | Contract Bid opening, BBCI promotion, Elephant   | [ ] not started |
| D     | Manager rules, Company Credits, large city tiles | [ ] not started |
| E     | MIK 2 optional ruleset                           | [ ] not started |
| F     | `g_1853v2` — 2009 edition overrides              | [ ] not started |
| G     | Tests, wiki, PR                                  | [ ] not started |

**Always complete prerequisites before advancing a phase.**
Phase F can start in parallel with D (after C is done).

---

## Key decisions still open (resolve before the relevant phase)

| # | Question                                                        | Blocks  |
|---|-----------------------------------------------------------------|---------|
| 1 | Mayfair/Lookout/Tresham permissions confirmed?                  | Phase G |
| 2 | Hex coordinate system for map constants?                        | Phase A |
| 3 | Company Credits: separate `cc_cash` or currency-type flag?      | Phase D |
| 4 | Frontend supports dashed-line metre gauge tile rendering?       | Phase B |
| 5 | Sealed-bid in async play: hidden input or system-random?        | Phase C |
| 6 | BBCI as game option flag or always-present Major/Minor toggle?  | Phase A |
| 7 | MIK 2 Director's Share cards: separate cert type or modifier?   | Phase E |
| 8 | v2 enhanced movement: wider stock market board asset needed?    | Phase F |

---

## Files to create — checklist

### g_1853
- [ ] `lib/engine/game/g_1853/meta.rb`
- [ ] `lib/engine/game/g_1853/entities.rb`
- [ ] `lib/engine/game/g_1853/map.rb`
- [ ] `lib/engine/game/g_1853/trains.rb`
- [ ] `lib/engine/game/g_1853/game.rb`
- [ ] `lib/engine/round/contract_bid.rb`
- [ ] `lib/engine/step/1853/contract_bid.rb`
- [ ] `lib/engine/step/1853/mail_train.rb`
- [ ] `lib/engine/step/1853/mik2_card_action.rb` *(Phase E)*
- [ ] `public/logos/1853/EIR.svg`
- [ ] `public/logos/1853/GIP.svg`
- [ ] `public/logos/1853/NWR.svg`
- [ ] `public/logos/1853/BNR.svg`
- [ ] `public/logos/1853/BBCI.svg`
- [ ] `public/logos/1853/MSM.svg`
- [ ] `public/logos/1853/SIR.svg`
- [ ] `public/logos/1853/BAR.svg`
- [ ] `spec/lib/engine/game/g_1853_spec.rb`
- [ ] `spec/lib/engine/round/contract_bid_spec.rb`

### g_1853v2
- [ ] `lib/engine/game/g_1853v2/meta.rb`
- [ ] `lib/engine/game/g_1853v2/entities.rb`
- [ ] `lib/engine/game/g_1853v2/map.rb`
- [ ] `lib/engine/game/g_1853v2/game.rb`
- [ ] `public/logos/1853/ECR.svg`
- [ ] `spec/lib/engine/game/g_1853v2_spec.rb`

---

## Rules for Claude Code in this worktree

- Always consult `~/18xx-docs/1853/CLAUDE.md` for detailed mechanic specifications before implementing any phase.
- When in doubt about a rule, ask — do not invent behaviour.
- Do not modify files outside `lib/engine/game/g_1853/`, `lib/engine/game/g_1853v2/`, `lib/engine/round/contract_bid.rb`, `lib/engine/step/1853/`, `public/logos/1853/`, or the spec files listed above.
- Run `bundle exec rspec spec/lib/engine/game/g_1853_spec.rb` after every Phase A/B/C/D step.
- Never run `rails db:migrate` or modify the database schema.
