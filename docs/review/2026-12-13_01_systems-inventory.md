# Structural review, part 1: systems inventory and first read

*Design chat, 2026-12-13. Finish Plan Decision 0. Read from `main` at e38e1e8 (code unchanged since PR #80, 2026-09-21). Verdicts here are the design chat's recommendations. Nothing is ruled until Tony confirms in his own words.*

## Health check (run today)

| Check | Result |
|---|---|
| Unit tests (`npm test`, 27 files) | 154 / 154 pass |
| Build (`npm run build`) | passes, 454 kB JS (145 kB gzip), 65 kB CSS |
| Lint | 0 errors, 5 fast-refresh warnings |
| Code size | ~13,000 lines in `app/src` (tests excluded) + ~840 lines of simulator / host scripts |
| `// DESIGN-OPEN` markers | 66 across 15 files; most in combat (enemies, rewards), recipes, items |
| Art | 8 PNGs in `public/` against a 63-file manifest |
| Save | `SAVE_VERSION` 6; wipe-on-change policy, no migrations |

The codebase is healthy: it builds, it's tested, and nothing is broken. The game has an engine with almost no content on it, and its balance is unsolved.

## Systems: what exists and the first-read verdict

Keep = sound, tested, serves any version of this game. Rework = the idea stays, the shape or numbers change. Cut = remove or retire.

### Trunk (engine)

| System | Where | Tests | Verdict | Why |
|---|---|---|---|---|
| Save / ids / export-import | `save/` | yes | **Keep** | Versioned, tested, small. Needs migrations only at TestFlight prep. |
| Combat resolver (pre-rolled script, auto-resolve) | `combat/simulate.js`, `derive.js` | yes | **Keep** | Deterministic and seedable, which is what powers the simulator. It's only up for review if the direction adds player-tapped combat. |
| Route map (web gen, states, travel, camera, run log) | `map/` (~2,700 lines) | yes | **Keep** | Took 20+ PRs of feel work and it's the game's one interactive surface. |
| Island map + Rally | `components/IslandWorldMap.jsx`, `RallyScreen.jsx` | partly | **Keep** | Done; waiting on art. |
| Item model engine (types, tiers, drops, craft gating, bag, sheet, equip flow) | `progression/` | yes | **Keep the engine, rework the numbers** | The data shape is good. The seven rungs and the ×1.8 tier curve are the balance problem (below). |
| Class-gem lattice engine | `lattice/` | yes | **Keep the engine, rework the content** | Generic and tested. 24 of 40 hexes have no content (Decision 4). |
| AFK / Hearth true idle (Gather, Process, Train) | `afkRuntime.js`, `AfkScreen.jsx` | yes | **Keep the runtime, rework gathering** | Accrual is correct. Gathering is family-level with no skills or mastery, so it's the thinnest system the player touches. |
| Resonance + Bond / Craft upgrades (Player tab) | `player/` | yes | **Keep, review the readability** | Works. 12 upgrade lines may be too many choices for a phone screen. Look at it in the playtest. |
| Theme / four brackets / Style Bible tokens | `theme/`, `components/ui/` | yes | **Keep** | Solid. Art is what's missing, not the chrome. |
| Progression simulator | `scripts/sim/` | n/a | **Keep** | It's the most useful balance tool the project has. |
| Debug trace + test-numbers mode | `debug/` | yes | **Keep** for development | Hide it from players at ship. |

### Structure problems

| Item | Verdict | Why |
|---|---|---|
| `AppRoot.jsx`, 829 lines, holds the app's state and wiring | **Rework before new systems** | Every new system has to pass through it. Split it into a game-state store plus per-tab containers. Do this first if we keep building. |
| Lock docs: 18 locks, several partly superseded (Dual-Mode, Node Map, Tab Bar, Class Gems Live, RouteMap v2/v3 seal lines, Combat v2 §4) | **Rework** | Collapse them into one current spec per system, and move the history to `_archive`. Five lock fixes are already owed (Decision 5). |
| `Eldrathor_Handoff_Doc.md` (current only to PR #54) | **Cut** | `CLAUDE_HOME_HANDOFF.md` + `FINISH_PLAN.md` cover it. |
| Host-mode PowerShell scripts (keep-alive, detached dev server) | **Cut or replace** | They're tied to one Windows PC. A hosted preview build would serve phone playtests better. |
| Test tools in Settings ("Grant test gems", "Test fight length") | **Cut at ship** | Already on the list. |

### Balance (the biggest open problem)

What the simulator found across PRs #74 to #80:
- The ×1.8-per-tier weapon curve outruns enemy health, so enemies need ×437 health by area 9. An upward ×1.2 curve keeps gear current-tier.
- Gems are the biggest single piece of power. Weapon rarity barely moves a boss (one rung is +14 to 17%).
- With "survival walls", gear becomes the wall again, but the 2-hour player still reaches the dragon in about 100 days against a 150-day target.

**Verdict: rework.** The seven-rung ladder adds little when rarity barely matters. Simplify it to five rungs or fewer, adopt the ×1.2 curve, and make gems plus armor the wall-breakers. This is one coherent rebalance, not ten separate rulings.

### Not built (content and platform)

Enemy rosters and behaviours (9 areas), boss mechanics (9 + Vaelyx), balance gates for areas 2 to 9, onboarding, sound, consumables, armor sockets and armor gems, gathering skills and mastery, court-art gems (parked), art (55 of 63 files), the Capacitor iOS wrap, backend, market dynamics, monetization.

## First-read ruling on rebuild vs. keep

**Recommendation: don't rebuild from scratch. Keep the trunk, and rework at the system level.** The roughly 13,000 lines that exist are tested and mostly sound. What blocks the game is balance numbers, content and art, and a rebuild solves none of those. Three things would change that call:

1. **Player-tapped combat**, which came up in the Eldara exploration, would mean reworking the resolver and fight screen. That's a major rework, but still not a rebuild.
2. **An MMO-style shared world or real-time multiplayer** would mean a server-authoritative backend under save and combat. That's the one direction that justifies rebuilding the state layer.
3. **A Steam-first, landscape, desktop layout** would mean reworking the UI shell. The logic layers carry over.

## Next in the review

1. Tony rules on the direction questions above (combat model, multiplayer scope, platform). They decide which verdicts stand.
2. Playtest pass on a hosted build Tony can open on his phone, to judge feel per system (Hearth, Player tab, item sheet, route map).
3. Part 2: one verdict per system, locked, then the rewritten Finish Plan work list.
