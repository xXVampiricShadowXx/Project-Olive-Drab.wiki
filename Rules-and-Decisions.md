# Rules and decisions

## Rules authority

The wiki is explanatory only. The version-controlled repository files on `main` are authoritative for current procedures. Start with the [Prototype Packet Index](https://github.com/xXVampiricShadowXx/Project-Olive-Drab/blob/main/docs/game-design/09-prototype-packet-index.md), which gives the packet's read order and boundaries, then follow its links to the relevant rule.

The [Rules Index](https://github.com/xXVampiricShadowXx/Project-Olive-Drab/blob/main/docs/game-design/02-rules-index.md) tracks prototype coverage. A checked topic means the packet covers it sufficiently for the current scope; it does **not** mean the rule has been validated in a human test. Unchecked topics are deferred or await validation, not automatically blockers for the narrow first test.

## Rule-source map

| Topic | Canonical source |
|---|---|
| Objective, scope, and design boundaries | [Project Brief](https://github.com/xXVampiricShadowXx/Project-Olive-Drab/blob/main/docs/game-design/00-project-brief.md) |
| Player activity loop | [Core Game Loop](https://github.com/xXVampiricShadowXx/Project-Olive-Drab/blob/main/docs/game-design/01-core-loop.md) |
| GM authority, player roles, hierarchy, information boundaries | [Game Master and Player Roles](https://github.com/xXVampiricShadowXx/Project-Olive-Drab/blob/main/docs/game-design/04-game-master-and-player-roles.md) |
| Scenario assumptions and first-test boundaries | [First Prototype Scenario](https://github.com/xXVampiricShadowXx/Project-Olive-Drab/blob/main/docs/game-design/05-first-prototype-scenario.md) |
| Orders, clock, communication, reports, continuity | [Prototype Operating Procedure](https://github.com/xXVampiricShadowXx/Project-Olive-Drab/blob/main/docs/game-design/06-prototype-operating-procedure.md) |
| Routine action timing | [Timing and Action Aids](https://github.com/xXVampiricShadowXx/Project-Olive-Drab/blob/main/docs/game-design/07-timing-and-action-aids.md) |
| Control, primary result, ending procedure | [Control and Victory Conditions](https://github.com/xXVampiricShadowXx/Project-Olive-Drab/blob/main/docs/game-design/08-control-and-victory-conditions.md) |
| Map geometry, terrain, approaches, information layers | [Town Map and Terrain Sectors](https://github.com/xXVampiricShadowXx/Project-Olive-Drab/blob/main/docs/game-design/12-town-map-and-terrain-sectors.md) |
| Contact and contested-action resolution | [Prototype Combat and Contested Actions](https://github.com/xXVampiricShadowXx/Project-Olive-Drab/blob/main/docs/game-design/13-prototype-combat-and-contested-actions.md) |
| Commander identity and safe roleplay | [Prototype Roleplay Layer](https://github.com/xXVampiricShadowXx/Project-Olive-Drab/blob/main/docs/game-design/17-prototype-roleplay-layer.md) |

## Decision history and validation status

The four audited rule-owner clarifications for issues #127, #146, #155, and #164 are incorporated in the current packet through merged [PR #168](https://github.com/xXVampiricShadowXx/Project-Olive-Drab/pull/168) and recorded in the [Rule-Owner Decisions page](https://github.com/xXVampiricShadowXx/Project-Olive-Drab/blob/main/docs/game-design/18-open-rule-owner-decisions.md). [PR #171](https://github.com/xXVampiricShadowXx/Project-Olive-Drab/pull/171) reconciled the repository's status wording. Human-playtest validation remains pending; use the current rule text on `main` as authoritative.

The following four dispositions for issue #173 are recorded in the same source page:

| Question | Recorded disposition |
|---|---|
| Resuming after a pause | The GM decides when play resumes after discussing readiness with the players. |
| Succession in a two-player game | Succession and temporary command do not apply when there is only one commander per side; no succession contacts are required. The broader procedure remains for games with additional eligible commanders. |
| Observer role | Observers are a playtest-only role: they watch and document, do not post unless engaged by a commander or GM, and are not part of the final actual game. |
| Scenario clock rate | Scenario time advances at the same rate as real time: one real-time minute equals one scenario-clock minute. |

These summaries reflect recorded dispositions only. Human-playtest validation remains pending.

The two secondary conditions—Preservation and Evacuation—are in play; neither is selected in advance. The GM publishes both to both commanders before the first order, then determines after the game ends whether either side achieved either condition. They do not override the primary objective. Information discipline is a separate standing expectation throughout play, not a secondary condition. Consequences for breaches are pending a rule-owner decision in [issue #179](https://github.com/xXVampiricShadowXx/Project-Olive-Drab/issues/179); no penalty is specified here. These decisions are recorded in merged [PR #178](https://github.com/xXVampiricShadowXx/Project-Olive-Drab/pull/178) and [PR #180](https://github.com/xXVampiricShadowXx/Project-Olive-Drab/pull/180), and the current [Rule-Owner Decisions page](https://github.com/xXVampiricShadowXx/Project-Olive-Drab/blob/main/docs/game-design/18-open-rule-owner-decisions.md). Human-playtest validation remains pending.

## How to handle uncovered cases

During live play, use the applicable repository procedure. If it does not cover a case, the documented GM process is to make a temporary ruling, state and record its basis, apply it consistently to materially equivalent situations, and retain the gap for post-game review. See [Fairness and Disputed Rulings](https://github.com/xXVampiricShadowXx/Project-Olive-Drab/blob/main/docs/game-design/04-game-master-and-player-roles.md). A temporary ruling is not a permanent owner decision.
