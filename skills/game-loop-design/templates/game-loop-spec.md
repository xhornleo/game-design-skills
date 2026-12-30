# Game loop spec

Copy this file into the game repo (for example `design/game-loop-spec.md`) and fill every section before generating gameplay code, content, or polish.

Skill: [`../SKILL.md`](../SKILL.md)  
Case studies: [`../references/case-studies.md`](../references/case-studies.md)

## Diagnosis

- **Mode:** A (new game) / B (retrofit existing demo)
- **Project stage:** new prototype / vibe-coded demo / retention audit / feature addition
- **Player fantasy:**
- **Existing toy or verb to keep:**
- **First 90 seconds today:**
- **Next 90 minutes today:**
- **Missing loop layer:** core / session / meta / economy / escalation / choices / feedback / return hooks

## 1. Core loop

**One sentence:** Action → Reward → Reinvestment → Escalation

- **Primary verb:**
- **Why it feels good alone:**
- **Immediate result of a successful verb:**
- **Immediate result of a failed verb:**

## 2. Session loop (5–30 minutes)

- **Start:**
- **Goal:**
- **Pressure / risk:**
- **End state (win):**
- **End state (loss):**
- **Payout:**
- **Next-goal hint shown at end:**

## 3. Meta loop

- **What persists after quit:**
- **What the player spends or unlocks:**
- **How the next session's decisions or options change:**
- **What is banked on loss:**

## 4. Economy design

Design sinks first.

| Resource | Soft or scarce | Faucets (sources) | Sinks (spends) | Reinvestment path |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |
|  |  |  |  |  |

- **Mild pinch point:** which upgrade feels valuable but reachable, and when
- **Starvation risk:**
- **Inflation / dead-resource risk:**

## 5. Progression system

- **Vertical (power):**
- **Horizontal (options / verbs / contexts):**
- **Leveling, unlocks, or tech tree:**
- **Early game feel:**
- **Mid game feel:**
- **Late game feel:**
- **Decision changed by the first meaningful unlock:**

## 6. Escalation plan

- **After the player invests, the next cycle demands or offers:**
- **New behaviors:**
- **New constraints:**
- **New tradeoffs:**
- **Number scaling used only as support, not as the plan:**

## 7. Meaningful choices

At least one decision per cycle that affects the next.

| Cycle moment | Decision | Option A | Option B | How it changes the next cycle |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

## 8. Feedback and juice for the core verb

- **Input response:**
- **Success feedback (visual / audio / motion):**
- **Failure feedback:**
- **Reward feedback:**
- **Readability:** what happened, what I got, what I can do next

## 9. Return hooks

Why start a second session? Name concrete hooks.

- [ ] Unfinished upgrade
- [ ] New option, tool, character, or site waiting
- [ ] Collection or unlock progress
- [ ] High score or mastery target
- [ ] Short-term goal or contract
- [ ] Story or discovery beat
- [ ] Other:

## Data structure blueprint

```text
Resource { id, name, kind: soft|scarce, faucetIds[], sinkIds[] }

Unlock {
  id,
  cost[],
  requires[],
  grants: verb|option|stat,
  changesDecision
}

Session {
  startState,
  goal,
  failCondition,
  endRewards[],
  nextGoalHint
}

SaveState {
  currencies,
  unlocks[],
  collection[],
  bestScores[],
  lastSessionSummary
}
```

Repo mapping (files / systems):

- Resources:
- Unlocks:
- Session flow:
- Persistence:

## Implementation plan

Priority: loop systems before new content or visual polish.

1. Core verb + juice:
2. First faucet + first sink:
3. Session start / goal / end:
4. Persistence:
5. First decision-changing unlock:
6. First non-numeric escalation:
7. Return-hook UI:
8. Only then content / polish:

## Anti-pattern checklist

Mark pass or fail. Any fail blocks "done."

- [ ] **5-minute rewardless verb test:** core action is worth repeating with rewards and progression removed
- [ ] **Every faucet has a meaningful sink**
- [ ] **Sinks were designed first**
- [ ] **Upgrades change decisions or verbs**, not only numbers
- [ ] **At least one choice per cycle** affects the next cycle
- [ ] **Session has start, goal, and end**
- [ ] **Meta progress changes future play**
- [ ] **Loss banks something useful** when the genre allows
- [ ] **No treadmill:** progression is not pure number inflation
- [ ] **No dead resources:** nothing accumulates with no spend or purpose
- [ ] **Systems are few and tightly connected**
- [ ] **Second session has a named reason**
- [ ] **Feedback is immediate and readable**

## Flags

- Treadmills:
- Dead resources:
- Disconnected features:
- Open design risks:
