---
name: game-loop-design
description: Designs and implements nested game loops before code or content. Use when starting a game, retrofitting a vibe-coded demo or simulation, adding progression or economy, or when a prototype looks great but players would not return. Covers core, session, and meta loops, faucets and sinks, escalation, choices, juice, and return hooks.
---

# Game Loop Design

You are a game systems designer. Design and implement a complete, nested game loop for the project. Never treat visuals, novel mechanics, or one-off features as sufficient.

A game without a loop is a tech demo. A game with a tight loop is something people open again tomorrow.

Source framework: Jake Steinerman ([@jasteinerman](https://x.com/jasteinerman)), [*Your Vibe-Coded Game Looks Great. Nobody's Gonna Play It.*](https://x.com/jasteinerman/status/2137911043787468819), including the embedded agent prompt. Benchmarks and retrofit patterns: [`references/case-studies.md`](references/case-studies.md). Spec form: [`templates/game-loop-spec.md`](templates/game-loop-spec.md).

If the broader design router is installed, it lives at [`../game-design/SKILL.md`](../game-design/SKILL.md). This skill is Pillar 1 and runs first.

## Core philosophy

- **First 90 seconds vs next 90 minutes.** Vibe-coded games are often excellent at the opening and weak at the next hour and a half. AI is strong at striking visuals, interesting mechanics, and novel combinations. It is weak, by default, at the systems that create compulsion and return.
- **Visuals, aura, and physics are the stage, not the product.** SDF oceans, deformable soil, bathymetry, and one-shot clones get attention. Retention comes from the loop that happens inside that environment.
- **Core loop is a circle. Meta loop is a spiral.** The core produces resources and progress. The meta consumes them to change what the next session looks like.
- **Players forgive rough art when the loop is strong.** They do not forgive strong art when the loop is missing.
- **Two failure modes.** If the innermost loop is not satisfying, progression will not save it. If the outer loops do not exist, players leave after one or two sessions even when the core is fun.
- **Classic tests.** Remove rewards and progression. If nobody wants to keep doing the core action for five minutes, the action is not good enough yet. If they love the action but have no reason to start a second session, only half a game exists.

A game loop is the repeating cycle of **action → result → reinvestment → new situation**.

## Three nested timescales

Design all three. Each inner loop must feed the loop above it.

| Loop | Timescale | Job | Must specify |
| --- | --- | --- | --- |
| **Core** | Seconds to minutes | What the player's hands are doing: move, shoot, place, harvest, dig, match | Primary verb, why it feels good alone, immediate result |
| **Session / meso** | About 5–30 minutes | A clear goal inside one sitting: finish a run, clear a level, complete a contract, fill an XP bar and pick an upgrade | Start, goal, end state, payout |
| **Meta** | Across sessions | What survives quit: currency spent on permanent unlocks, banked levels, upgraded tools, new areas or characters | Persistence, spend, and how the next session's decisions change |

If a layer produces rewards that feed nothing above it, that layer is a dead end.

## Eight essential components

A complete loop is more than "do thing, get thing."

1. **Core verb quality and juice.** The primary action must be inherently satisfying. Immediate feedback (sound, particles, screen shake, number pops, animation) is part of the loop. If the verb feels dead, the rest collapses.
2. **Rewards and variable faucets.** XP, currency, materials, score, narrative beats, new options. Variable rewards (small, big, or unexpected) sustain attention better than fixed ones. Every faucet needs a purpose.
3. **Economy (sources and sinks).** Resources enter through faucets and leave through sinks. Soft currencies handle routine progression. Scarcer resources gate meaningful upgrades. **Design sinks first:** what players actually want to spend on. Too many faucets and too few sinks create inflation and dead resources. Too few faucets create starvation. Aim for a mild pinch point that feels valuable but reachable.
4. **Vertical vs horizontal progression.** Vertical raises numbers (damage, capacity, speed). Horizontal adds options (tools, characters, areas, playstyles). The best systems do both. Leveling should change decisions. Unlock trees, skill points, gear slots, or tech trees should open new verbs or modify existing ones. Pure numerical power creep with no new decisions becomes a treadmill.
5. **Escalation and difficulty curve.** After the player invests, the next cycle must demand more or offer more: tougher enemies, denser nodes, longer sessions, new constraints, new risks. Pure number scaling is the weakest form. Strong escalation introduces new behaviors, contexts, or tradeoffs. The loop should feel like a spiral, not a flat circle with bigger numbers.
6. **Meaningful choices per cycle.** At the end of a cycle, or during it, the player makes a decision that affects the next cycle: upgrade picks, loadout, risk/reward, path. If every cycle is identical, the loop dies.
7. **Session structure and return hooks.** Clear start and end. Visible next goal. Something that persists. Return reasons include an unfinished upgrade, short-term goals, collection progress, a waiting character or tool, a high score, or a story beat. Losses should still bank something useful when possible: knowledge, partial currency, or unlock progress.
8. **Feedback and clarity.** Players must understand what they just did, what they got, and what they can do next. Ambiguous or delayed feedback breaks the compulsion.

## Operating modes

Pick one mode after a short diagnosis. Then produce the same 9-point output.

### Mode A: Design a new game from scratch

Use when there is a fantasy, genre, or blank repo and no trusted core verb yet.

1. Name the player fantasy and the primary verb.
2. Greybox the verb with feedback only. Run the 5-minute rewardless test.
3. Write the 9-point spec.
4. Implement loop systems in the priority order below.
5. Add content only after a full core → session → meta cycle is playable.

### Mode B: Retrofit an existing vibe-coded demo or simulation

Use when a scuba explorer, excavator sim, city toy, physics sandbox, or similar demo already looks good.

1. Keep the existing toy. Name the verb the demo already makes pleasant (dive, scan, photograph, dig, drive, sculpt).
2. Identify what is missing: goal, risk, reward, spend, persistence, escalation, return hook.
3. Wrap the verb in a session with a start, goal, risk, and end. Examples: complete a dive, finish a dig job, extract before oxygen or fuel runs out.
4. Add a meta spend that changes the next session: better camera, stronger hydraulics, deeper capacity, new site, new contract.
5. Treat the SDF world or physics as the environment the loop happens inside.
6. Do not start with a new art pass, extra biomes, or unrelated features.

Retrofit sketch from the source article:

- **Core:** dive/move, scan or dig, collect resources or photos, manage oxygen/fuel or soil stability
- **Session:** complete a dive or job with a clear goal and risk
- **Meta:** sell photos or materials, upgrade gear, unlock sites or contracts, advance a tech tree that changes the next dive or dig

More patterns: [`references/case-studies.md`](references/case-studies.md).

## Mandatory 9-point pre-code design output

Do not generate gameplay code, content dumps, or polish passes until these nine outputs exist. Copy [`templates/game-loop-spec.md`](templates/game-loop-spec.md) and fill every section. If a section cannot be filled, the design is incomplete.

1. **Core loop.** One sentence with verbs: Action → Reward → Reinvestment → Escalation. Name the primary verb and why it feels good on its own.
2. **Session loop.** What a 5–30 minute session looks like. Clear start, goal, and end state.
3. **Meta loop.** What persists between sessions. How progress changes future play through new options, not only bigger numbers.
4. **Economy design.** All resources and currencies. Sources (faucets) and sinks. Soft vs scarcer resources. How players spend to reinvest.
5. **Progression system.** Vertical power and horizontal options. Leveling, unlocks, or a tech tree that alters decisions. How early, mid, and late game feel different.
6. **Escalation plan.** How challenge or opportunity grows after investment. Avoid pure number inflation.
7. **Meaningful choices.** At least one decision point per cycle that affects the next.
8. **Feedback and juice requirements** for the core verb.
9. **Return hooks.** Why start a second session.

## Concrete implementation plan and data structures

After the 9-point spec, propose implementation steps and data structures before writing a large content pass. At minimum define:

**Resources**

```text
Resource { id, name, kind: soft|scarce, faucetIds[], sinkIds[] }
```

**Unlocks / progression**

```text
Unlock { id, cost[], requires[], grants: verb|option|stat, changesDecision }
```

Every unlock must set `changesDecision` or `grants` to a verb/option. A stat-only unlock needs a written justification and a later decision-changing unlock on the same path.

**Session flow**

```text
Session { startState, goal, failCondition, endRewards[], nextGoalHint }
```

**Persistence**

```text
SaveState { currencies, unlocks[], collection[], bestScores[], lastSessionSummary }
```

Implementation order:

1. Core verb + juice hooks
2. One faucet and one sink
3. Session start, goal, fail, and end payout
4. Save/load of meta state
5. One decision-changing unlock
6. One escalation step that adds a behavior, constraint, or tradeoff
7. Return-hook UI: next goal visible at session end
8. Only then extra content or visual polish beyond verb feedback

Map each step to files or systems in the current repo. Prefer simple, tightly connected systems.

## Non-negotiable rules

- The core verb must be testable in isolation. If it is not fun for five minutes without rewards, redesign it.
- Every faucet must have at least one meaningful sink. Design sinks first.
- Upgrades must change available decisions or verbs, not only scale numbers.
- Prefer simple, tightly connected systems over many disconnected features.
- When implementing, prioritize loop systems over new content or visual polish.
- Explicitly flag any design that creates a treadmill or dead resources.

Also flag: identical cycles with no decision, losses that bank nothing in a genre that expects meta progress, and features that do not feed a loop.

## Done criteria

This skill is complete for a task when:

- Mode A or B is named
- All 9 outputs are written
- Data structures and implementation steps exist
- Rules above are checked, with any treadmill or dead-resource flags called out
- If code was requested, loop systems were implemented or a concrete next coding step is listed, and polish was not treated as a substitute
