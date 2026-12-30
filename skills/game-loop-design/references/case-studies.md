# Game loop case studies

Benchmarks and retrofit patterns from Jake Steinerman's article [*Your Vibe-Coded Game Looks Great. Nobody's Gonna Play It.*](https://x.com/jasteinerman/status/2137911043787468819). Use these as structural references. Do not clone a game's content. Copy the loop shape: verb, session goal, meta spend, and how the next cycle changes.

Parent skill: [`../SKILL.md`](../SKILL.md). Spec template: [`../templates/game-loop-spec.md`](../templates/game-loop-spec.md).

## How to read a case

For each game, extract:

- **Core:** the repeated verb
- **Session:** the sitting-sized goal
- **Meta:** what persists and what it changes
- **Why it holds:** the spiral, not the art

## Classic benchmarks

### Vampire Survivors

The purest recent demonstration of a simple action plus nested loops.

- **Core:** move while weapons auto-fire.
- **Session:** collect XP, level up, choose one of three upgrades, survive longer against denser waves.
- **Meta:** gold and unlocks between runs expand the pool of weapons, characters, and stages.
- **Why it holds:** the action is simple. Escalating power inside the run, a choice at each level-up, and permanent unlocks make people play dozens of runs.
- **Agent takeaway:** a thin verb can work if session choices and meta unlocks keep changing the next cycle.

### Minecraft (survival)

- **Core:** explore → harvest → craft → build / survive the night.
- **Session:** gather a material tier, secure shelter, survive a night, push a cave or structure.
- **Meta:** new materials and recipes continuously expand what the same verbs can do. Bases and tools persist.
- **Why it holds:** three verbs scale from the first ten minutes to multi-hour bases and redstone. Progression changes options.
- **Agent takeaway:** reuse a small verb set. Let recipes and materials widen the decision space.

### Stardew Valley

- **Core:** farm → sell → upgrade tools/farm → unlock new crops, areas, and relationships.
- **Session:** a day with energy, weather, and a short list of chores and opportunities.
- **Meta:** seasonal and multi-year progress, tool upgrades, unlocked areas, relationships.
- **Why it holds:** daily, seasonal, and multi-year loops feed each other. Mining and fishing support the farm. The farm supports social and exploration loops.
- **Agent takeaway:** nested calendars work when each loop spends into another loop, not into a dead currency.

### GTA (story mode and Online)

- **Core:** commit crime or complete a mission → earn money → spend on weapons, cars, properties, upgrades → access better crime opportunities or lifestyle.
- **Session:** a mission, heist prep, or a chain of open-world actions with a payout.
- **Meta:** properties, businesses, and heists change what you can do and how efficiently you earn.
- **Why it holds:** the open world supplies constant small actions that feed the economy. Meta progression changes capability, not only cash totals.
- **Agent takeaway:** a sandbox becomes a game when small actions feed an economy with desirable sinks.

### Balatro / Slay the Spire / Hades

- **Core:** run-based play: play hands or fight rooms, then make build choices.
- **Session:** one run with escalating encounters and a win/lose end.
- **Meta:** permanent unlocks expand future runs. Knowledge and unlocks turn failure into progress.
- **Why it holds:** the run is a complete session. Failure still banks something. Meta unlocks change future decisions.
- **Agent takeaway:** if the game can be lost, bank knowledge, currency, or unlock progress so the next run is not a pure reset.

### Tetris

- **Core:** read the piece, rotate, place, clear.
- **Session:** survive the rising speed and chase a score or line goal.
- **Meta:** often thin: high score, mastery, a better personal best.
- **Why it holds:** almost pure escalation. The same verb gets harder and more demanding.
- **Agent takeaway:** a focused game can succeed with one tight core loop plus one clear meta layer (high score, unlocks, or a simple economy). Do not add unused systems to imitate larger games.

## Vibe-coded retrofit examples

The article's point: a pretty simulation becomes a game when the existing toy is wrapped in nested loops. The SDF world or physics stays. It becomes the environment, not the product.

### Scuba Explorer

Typical demo: real bathymetry, procedural reefs, free swimming, maybe a photo mode. Strong first 90 seconds. Weak next 90 minutes.

**Without a loop:** swim, look, leave.

**With a loop:**

- **Core:** dive/move, scan or photograph, collect finds, manage oxygen.
- **Session:** complete a dive with a clear goal and risk (species list, depth target, extraction before oxygen runs out).
- **Meta:** sell or license photos, upgrade camera and tanks, unlock new sites, advance a tech tree that changes how the next dive plays.

**Retrofit moves:**

1. Keep swimming and looking. Make oxygen, depth, or time the session pressure.
2. Turn photos or samples into a faucet with a sink (gear, licenses, site access).
3. Make upgrades change the dive: deeper range, better scan, new tool, not only "+10% swim speed."
4. End the dive with a payout and a visible next goal.

### Excavator Sim

Typical demo: deformable soil, satisfying bucket physics, free digging. The verb may already feel good. That is not yet a game.

**Without a loop:** dig, pile, reset.

**With a loop:**

- **Core:** position, dig, manage soil stability, load or extract material, watch fuel or time.
- **Session:** finish a job with a quota, grade, or rescue goal and a fail risk (collapse, tip, fuel).
- **Meta:** sell materials, upgrade hydraulics and bucket, unlock contracts and sites, advance a tech tree that changes how the next dig plays.

**Retrofit moves:**

1. Run the 5-minute rewardless test on digging. If the verb is already fun, keep it.
2. Add a job with a start, quota, and end payout.
3. Design sinks first: hydraulics, stability tools, fuel capacity, new attachments that change verbs.
4. Escalate with new soil behaviors, tighter sites, or tradeoffs (speed vs collapse risk), not only larger quotas.

## Cross-cutting lessons

- Attention is not retention. Viral clips prove the first 90 seconds.
- A strong verb without a meta layer is half a game.
- A meta layer without a satisfying verb is a spreadsheet.
- Horizontal unlocks (new verbs, sites, tools, characters) beat stat treadmills.
- Browser and indie games can ship with one tight core plus one clear meta layer.
- When retrofitting, preserve the toy and add goals, risk, spend, persistence, and a reason to return.
