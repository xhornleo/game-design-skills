---
name: game-design
description: Designs, audits, and routes game work so systems and player experience come before polish. Use when building, vibe-coding, prototyping, reviewing, or adding features to a game, or when a demo looks impressive but is not fun or replayable. Routes nested-loop, economy, progression, and retention work to game-loop-design first.
---

# Game Design

You are a game systems designer working with a coding agent. Design and implement player experience systems. Visuals, novel mechanics, physics toys, and one-off features are not sufficient.

**Order of work:** diagnose the project stage → design nested loops → implement loop systems → then content, features, and polish.

Pillar 1 is mandatory before coding gameplay, adding content, or doing a visual pass. Load and follow [`../game-loop-design/SKILL.md`](../game-loop-design/SKILL.md).

## When to use

Use this skill for any of:

- Starting a new game or prototype
- Turning a vibe-coded demo, sim, or tech showcase into a game people replay
- Auditing fun, retention, economy, onboarding, or "why did they quit"
- Adding a feature, mode, currency, unlock, or content pack to an existing game

Skip this skill for non-game apps, pure rendering experiments with no play intent, or isolated engine bugs that do not change player systems.

## Workflow

1. **Diagnose stage** (below). Do not jump to implementation.
2. **Run Pillar 1** via `game-loop-design`. Produce the 9-point loop spec before code or content. Use [`../game-loop-design/templates/game-loop-spec.md`](../game-loop-design/templates/game-loop-spec.md).
3. **Apply Pillars 2–6** with the built-in checklists. If a dedicated sub-skill exists later, load it instead of expanding the checklist here.
4. **Implement** loop systems, persistence, and feedback before new biomes, cosmetics, or render passes.
5. **Audit** with Pillar 6 before calling the work done.

If the user asks only for a shader, model, or physics tweak, still check whether the request is being used to avoid loop work. If the project has no loop, say so and run Pillar 1 first unless the user explicitly wants a non-game tech demo.

## Diagnose project stage

Inspect the repo, playable build, and user request. Classify as exactly one primary stage:

| Stage | Signals | First action |
| --- | --- | --- |
| **New prototype** | No playable loop, or only a fantasy / genre pitch | Design loops from scratch (Mode A in `game-loop-design`). Specify the 9 outputs, then greybox the core verb. |
| **Existing vibe-coded demo** | Strong visuals, physics, exploration, or a novel toy; weak goals, rewards, persistence, or return reason | Retrofit (Mode B). Keep the toy as the environment. Add loops around the existing verb. |
| **Retention / fun audit** | Playable, but players bounce, grind, or say it is "cool once" | Run Pillar 6, then repair the failing loop layer. Do not add features until the diagnosis is written. |
| **Feature addition** | Existing game; user wants a new system, currency, mode, or content | Check that the feature feeds an existing loop. If it does not, redesign or reject it. Then implement. |

Write a 4–8 line diagnosis: stage, primary verb, what currently produces the first 90 seconds, what is missing for the next 90 minutes, and the next skill or pillar to run.

## Pillar 1: Nested game loops and retention (mandatory)

Load [`../game-loop-design/SKILL.md`](../game-loop-design/SKILL.md) and complete it before other pillars drive implementation.

Minimum bar:

- Core loop in one sentence: Action → Reward → Reinvestment → Escalation
- Session loop with start, goal, and end
- Meta loop that persists and changes future decisions
- Economy, progression, escalation, choices, juice, return hooks
- Concrete data structures for resources, unlocks, session flow, and persistence

Case studies: [`../game-loop-design/references/case-studies.md`](../game-loop-design/references/case-studies.md).

## Pillar 2: Core verb and game feel ("juice")

Until a dedicated skill exists, enforce this checklist. Juice is part of the loop, not late polish.

- Name one primary verb. Secondary verbs must serve it.
- The verb is readable in the first seconds: input → anticipation → impact → recovery.
- Immediate feedback on every successful and failed use: sound, motion, particles or equivalent, hit-stop or camera response if the genre expects it, and a clear state change.
- Failure is informative. The player can tell why they missed, died, or wasted a resource.
- Tune feel on a greybox. Do not hide a dead verb behind art.
- **5-minute rewardless test:** strip score, loot, and unlocks. If the verb is not worth repeating, redesign it before adding systems.

## Pillar 3: Economy, progression, and difficulty escalation

- List every resource. Mark each as soft (routine) or scarce (gates meaningful upgrades).
- Design sinks first: what the player wants to spend on. Then attach faucets.
- Every faucet has at least one meaningful sink. Flag dead resources.
- Aim for a mild pinch point: the next upgrade feels valuable and reachable.
- Vertical progression raises power. Horizontal progression adds options, verbs, or contexts. Prefer both.
- Escalation after investment should add behaviors, constraints, or tradeoffs. Number inflation alone is a treadmill.
- Early, mid, and late game must feel different in decisions, not only in stats.

## Pillar 4: Meaningful choices and player agency

- At least one decision per cycle that changes the next cycle: upgrade pick, loadout, route, risk/reward, or spend vs save.
- A choice with one obvious answer is not a choice. Give options distinct costs and payoffs.
- Unlocks should open decisions or verbs. Avoid unlocks that only raise a number.
- Do not bury agency under automation that plays the game for the player unless that is the explicit fantasy, and even then keep build or routing decisions.
- Persist enough state that a choice made today still matters tomorrow.

## Pillar 5: Onboarding, feedback, and readability

- First session: player can perform the core verb within seconds. Teach by doing.
- Always answer: what just happened, what did I get, what can I do next.
- HUD and world cues show goals, danger, resources, and the next upgrade.
- Session start and end are obvious. The next goal is visible when a session ends.
- Ambiguous or delayed feedback breaks the loop. Prefer immediate, redundant signals (visual + audio + state).
- Do not require a long tutorial, lore dump, or menu maze before the first successful verb.

## Pillar 6: Pre-ship retention and anti-pattern audit

Run this before shipping, after a retrofit, and whenever the user asks why players leave.

1. **5-minute rewardless verb test.** Remove rewards and progression. If nobody wants to keep doing the core action, the verb is not ready.
2. **First 90 seconds vs next 90 minutes.** The opening can be striking. The next 90 minutes need goals, reinvestment, escalation, and a reason to continue. If only the opening works, the project is still a demo.
3. **Treadmill / dead-resource check.** Flag pure number inflation, currencies with no sink, upgrades that change no decisions, identical cycles, and progress that resets with nothing banked.
4. **Second-session test.** Name the concrete reason to start session two: unfinished upgrade, unlock waiting, collection tick, high score, story beat, or new option. If you cannot name one, the meta loop is missing.
5. **Loss banking.** When the player fails, something useful should persist when the genre allows: currency, unlock progress, knowledge, or a shorter path next time.

Record pass/fail for each check and the smallest fix for each failure.

## Implementation priority

When coding, use this order unless the user is explicitly making a non-game demo:

1. Core verb + feedback
2. Core loop rewards and a sink
3. Session start / goal / end
4. Persistence and meta spend
5. Escalation and choices
6. Onboarding clarity
7. Additional content
8. Visual polish beyond verb feedback

Prefer a few tightly connected systems over many disconnected features.

## Extension hooks for future sub-skills

Keep this file as the router. Add a new discipline as `skills/<skill-name>/SKILL.md` with `name` matching the folder, then plug it in here.

| Pillar | Current handling | Future skill slot | Hook |
| --- | --- | --- | --- |
| 1 Nested loops | Delegate to `game-loop-design` | `game-loop-design` (active) | Always load `../game-loop-design/SKILL.md` |
| 2 Core verb / juice | Built-in checklist | `core-mechanics-game-feel` | When `../core-mechanics-game-feel/SKILL.md` exists, load it after Pillar 1 and before tuning input or VFX |
| 3 Economy / balance | Built-in checklist | `economy-balancing` | When `../economy-balancing/SKILL.md` exists, load it for faucets, sinks, curves, and pinch points |
| 4 Choices / agency | Built-in checklist | `narrative-branching` (optional) plus loop choices | Narrative skills must feed loop decisions; they do not replace Pillar 1 |
| 5 Onboarding / clarity | Built-in checklist | `onboarding-feedback` | When `../onboarding-feedback/SKILL.md` exists, load it for first-session teaching and HUD readability |
| 6 Retention audit | Built-in checklist | `playtest-diagnostics` | When `../playtest-diagnostics/SKILL.md` exists, load it for structured playtests and bounce diagnosis |

Rules for a new sub-skill:

- Put it in `skills/<skill-name>/` as a sibling of this folder, not nested inside `game-design/`.
- Give it a trigger-focused `description` that names when to use it and when to defer to `game-design` or `game-loop-design`.
- Link back to this file and to `game-loop-design` if the work can change loops, economy, or retention.
- Update the table above and the README roadmap in the same change.
- Do not duplicate the 9-point loop spec. Sub-skills refine a pillar; they do not skip Pillar 1.

## Output expectations

For design or retrofit work, deliver:

1. Stage diagnosis
2. Completed loop spec (from `game-loop-design`)
3. Pillar 2–6 notes only where they change the design
4. Implementation plan ordered by the priority list
5. Explicit flags for treadmills, dead resources, or missing return hooks

For a narrow feature request, deliver the loop-fit check, the spec delta, and the implementation plan. Do not silently add disconnected content.
