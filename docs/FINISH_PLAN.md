# Eldrathor: finish plan

Written 2026-12-13 from the repo at commit "docs: session log — PR #80 survival walls" (2026-09-21) and the four chats in the old design project. The repo is the master: re-check anything here against it before acting.

## 1. Where the game stands

The repo has 236 commits. The last one is dated 2026-09-21, so the build has been idle for about twelve weeks. The brief queue is empty and Claude Code is waiting on design.

### Built and on main

- Island map with nine areas, Rally screen, route map (planar web, three node states, explore model, travel, camera, run log, sanctuaries, rares), Combat v2 resolver with fight and results screens.
- Save and resume with ids, export and import.
- XP, levels, Train. Hearth idle jobs (Gather, Process, Train) with offline summary.
- Milestone 2 lock 1: item model, bag, item sheet, six equip slots, equip flow (PRs #61, #65, #73).
- Milestone 2 lock 2: class gems on the lattice, gem-bound fragments, lattice screen (PR #70).
- Milestone 2 lock 3: Resonance ranks and rank-capped Bond and Craft upgrades, Player tab (PR #71).
- Four UI brackets, Style Bible chrome, art manifest with placeholders.
- Progression simulator and tuning proposals (PRs #74 to #80). These changed NO game numbers.

### Not built

- Gathering depth: per-skill levels, per-material mastery, armor sockets and armor gems, consumables (or a ruling to cut them).
- Enemy rosters and behaviours for all nine areas. Enemies are stat blocks with placeholder names.
- Boss mechanics for the nine bosses and Vaelyx.
- Balance gates for areas 2 to 9. Only area 1 is gated.
- Onboarding.
- Sound.
- Court-art gems (parked).
- Capacitor iOS wrap and TestFlight. Needs a Mac, Xcode and an Apple Developer account.
- Backend, market dynamics, renown and leaderboard, monetization.
- Art: the manifest had 58 of 63 files missing on 2026-09-15. A "Crafted World" direction was approved for Town.

## 2. Decisions, in order

Take these one at a time. Bring a ruling with a recommendation for each.

### Decision 0: structural review (added 2026-12-13, Tony's call; comes first)

Tony: the project sat for months, and the plan is a full structural review of everything built. Rebuilding the complete project and direction is fine if the review calls for it.

- Inventory every system built, from the code (`app/src/`), the locks and `docs/SYSTEMS_INVENTORY.md`.
- Give each system a verdict (keep, rework or cut), with the reason and what it costs to keep. Judge it against the code, the locks, how it plays, and whether it serves the game Tony wants now.
- Review the NEVER list and the platform too. They are inputs to the review, not fixed outcomes.
- Deliverable: one review doc in `docs/review/` in the repo, then a ruling on direction. Decisions 1 to 5 and the work list are re-ordered or rewritten from that ruling.

### Decision 1: the finish line

*On hold until Decision 0 is done. On 2026-12-13 the design chat recommended iOS on TestFlight first, with Steam later from the same web build. Tony has not confirmed it, and the review will feed it.* Correction to the note below: design doc §7f already allows monetization that sells time, convenience or cosmetics, as long as all of it can also be bought with Worldvein. Only paying for power conflicts with the NEVER list.

Is "finished" the locked iOS game on TestFlight, or the Steam-first blend?

- On 2026-11-23 Tony explored going Steam first with a later iOS port, and blending in ideas from the Steam idle game Eldara. Nothing was locked and nothing reached the repo.
- What he said he wanted in that exploration: keep Eldrathor's core mechanics; make combat less idle-click; rework gathering and farming toward Eldara's; Eldara-style UI and layouts, maybe brighter; no firm call on rebirths, leaning to long-term farming with an endgame leaderboard push instead; a microtransaction or subscription; a more MMO-type game.
- Several of those conflict with the NEVER list (resets, pay models, extra currencies). The old chat flagged this.
- Tech note from that chat: Eldara is Electron wrapping plain HTML and JS. Eldrathor's web build could ship to Steam the same way and to iOS through Capacitor, so platform order does not force a rewrite.
- He also liked why Eldara is easy to digest: one material tier ladder, few choices per skill, one sidebar with one screen per skill, a guided tutorial.

### Decision 2: the scope of version 1

Once the finish line is set, rule on what ships in v1:

- All nine areas plus Vaelyx, or a first slice of areas with the rest as updates.
- Backend, market dynamics, renown and monetization in or out. The Milestone plan put them in Milestone 4, after TestFlight.
- Consumables: build a short list or cut.
- Court-art gems: in or parked.

### Decision 3: balance

Tony's rulings so far are in `docs/notes/2026-09-19_progression-rulings.md`: ten walls including the dragon, every boss a wall, about equal hours per area, minimal healing, XP as the throttle, replaying zones is the game, gems much rarer.

Open, from `docs/balance/2026-09-19_proposal/READING.md`:

1. Efficient-route target of 210 hours (2-hour player about 7 months) or about 175 hours (about 5.5 months).
2. Flatten the weapon curve, or keep x1.8 per tier and accept very large enemy health.
3. Whether +10% per level, compounding, is what a level is worth.
4. Whether armor materials drop from fights so walls break by playing, not waiting.

Later simulator runs (`docs/balance/2026-09-20_proposal-five/READING.md`) moved past that first proposal and need reading before ruling: a five-rung item model, an upward tier curve (x1.2 per tier), walls tuned with gems and Bond upgrades, and "survival walls" (armor, monster mitigation). Findings there: gems are the largest single piece of power, weapon rarity alone barely moves a boss, and the 2-hour player lands near 100 days against a 150-day target.

Also open under balance:

- Gem acquisition. Leaning to shards that craft a gem of your choice. Not decided.
- Monster healing as an ability on some monsters, not blanket regeneration. To design.
- Worldvein sinks. The baseline spent 1.4% of income.
- What keeps people playing after the dragon.

### Decision 4: the lattice conflict

PR #70 shipped the lock's 40-hex geometry, but only the 16 July facets are written. 24 hexes are dormant, including two finisher hexes. Rule on filling them or shrinking the lattice.

### Decision 5: lock clean-up owed by the design chat

- Rarity ladder: `Eldrathor_Handoff_Doc.md` describes five rungs, `Eldrathor_Item_Model_Lock.md` seven, and the later simulator runs used five. Confirm which stands and make the docs agree.
- Item Model lock §6: amend to the equip flow Tony ruled on 2026-09-19 (shipped in PR #73).
- Style Bible §A heading: amend to the four-bracket table.
- RouteMap v2 and v3: remove the boss-seal lines (no boss seal, boss is the end of the road).
- Combat v2 §4: boss multipliers were superseded by the balance gates.
- Confirm the readings flagged in PRs #69 to #71: Ward and Keen as percentage points, Bond and gem as separate factors, Hearth slot = Gather slot, `rosterSize` as recruits hired, a polished Mythic T1 edging past an unpolished T3 Common.
- Names: the 224 weapon special names for `app/src/data/weaponNames.js` and the boss weapon names.
- Rewrite `docs/Eldrathor_Handoff_Doc.md`. It is current only through PR #54.

## 3. Work list after the decisions

Order assumes the locked iOS direction. On hold until Decision 0; re-order or rewrite from its ruling.

1. Balance: turn the chosen curve into game numbers and one enforced test per wall.
2. Gathering depth (or cuts).
3. Enemy rosters and boss mechanics, areas 1 to 3, with gates for areas 2 and 3.
4. Onboarding.
5. Playtest and tuning pass on areas 1 to 3.
6. Areas 4 to 9, the court bosses, Vaelyx.
7. Art drops per the manifest.
8. Sound.
9. Remove the temporary test tools before TestFlight: Settings "Grant test gems" (PR #72) and "Test fight length" (PR #77).
10. Capacitor iOS wrap and TestFlight.

## 4. Housekeeping

- An old GitHub token is visible in the old chat "Eldrathor iOS Claude". Tony should confirm it is deleted in GitHub settings.
- `CLAUDE.md` and `docs/AGENT_COORDINATION.md` still name the old project as the Design Chat.
- The PC keep-alive task that served the phone build (PRs #63 and #64) may not be running after twelve weeks. Check before the first playtest.

## Sources

- Repo `HaDeZs530/eldrathor`: `docs/CLAUDE_HOME_HANDOFF.md`, `docs/SESSION_LOG.md`, `docs/SYSTEMS_INVENTORY.md`, `docs/MILESTONE_2_PLAN.md`, `docs/notes/2026-09-19_progression-rulings.md`, `docs/balance/`.
- Old project chats: "Eldrathor iOS Claude", "Eldara and Eldrathor blend", "Designing class gem talent trees", "Map work".
