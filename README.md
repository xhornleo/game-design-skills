# Game Design Skills

A modular Agent Skills collection for AI coding agents that build games. The goal is to stop shipping impressive 90-second tech demos that nobody plays twice.

These skills force a **systems and player-experience first** workflow. Visuals, physics, and novel mechanics are the stage. The product is a nested game loop: a satisfying core verb, a session with a start and end, and a meta layer that makes a second session worth starting.

Compatible with Cursor, Codex, Claude Code, and Antigravity. Each skill is a folder with `SKILL.md` (YAML frontmatter: `name`, `description`) plus optional `references/` and `templates/`.

## Skills and roadmap

| Skill | Status | Role |
| --- | --- | --- |
| [`game-design`](skills/game-design/SKILL.md) | Active | Umbrella framework and router. Diagnose project stage, then apply the six design pillars. |
| [`game-loop-design`](skills/game-loop-design/SKILL.md) | Active | Pillar 1 flagship. Nested loops, economy, progression, escalation, choices, juice, and return hooks. Mandatory before coding or adding content/polish. |
| Core Mechanics & Game Feel | Planned | Dedicated Pillar 2 skill for verb quality, input, and juice. |
| Economy & Balancing | Planned | Dedicated Pillar 3 skill for faucets, sinks, curves, and pinch points. |
| Narrative & Branching Systems | Planned | Story, quests, and choice graphs that feed the loop. |
| Onboarding & Feedback Clarity | Planned | Dedicated Pillar 5 skill for first-session teaching and readable feedback. |
| Playtest Diagnostics | Planned | Structured playtest, telemetry, and retention diagnosis. |

Until a planned skill exists, `game-design` carries a concise built-in checklist for that pillar and a documented hook for the future module.

## Quick start

Install **both** active skills. `game-design` routes loop work to `game-loop-design`.

```bash
git clone https://github.com/xhornleo/game-design-skills.git
cd game-design-skills
```

Copy or symlink the skill folders into the agent's skills directory. Prefer a symlink so updates stay in sync.

### Cursor

Project: `.cursor/skills/` or `.agents/skills/`  
User: `~/.cursor/skills/` or `~/.agents/skills/`

```bash
mkdir -p /path/to/your-game/.agents/skills
ln -s "$(pwd)/skills/game-design" /path/to/your-game/.agents/skills/game-design
ln -s "$(pwd)/skills/game-loop-design" /path/to/your-game/.agents/skills/game-loop-design
```

Invoke with `/game-design` or `/game-loop-design`, or ask the agent to design, audit, or retrofit a game.

### Codex

Repo: `.agents/skills/` (from the working directory up to the repo root)  
User: `~/.agents/skills/`

```bash
mkdir -p ~/.agents/skills
ln -s "$(pwd)/skills/game-design" ~/.agents/skills/game-design
ln -s "$(pwd)/skills/game-loop-design" ~/.agents/skills/game-loop-design
```

Mention `$game-design` or `$game-loop-design`, or describe the game task so Codex can select the skill.

### Claude Code

Project: `.claude/skills/`  
User: `~/.claude/skills/`

```bash
mkdir -p ~/.claude/skills
ln -s "$(pwd)/skills/game-design" ~/.claude/skills/game-design
ln -s "$(pwd)/skills/game-loop-design" ~/.claude/skills/game-loop-design
```

Invoke with `/game-design` or `/game-loop-design`.

### Antigravity

Workspace: `.agents/skills/`  
Personal: `~/.gemini/config/skills/` or `~/.agents/skills/`

```bash
mkdir -p ~/.agents/skills
ln -s "$(pwd)/skills/game-design" ~/.agents/skills/game-design
ln -s "$(pwd)/skills/game-loop-design" ~/.agents/skills/game-loop-design
```

Invoke with `/game-design` or `/game-loop-design`. Antigravity scans `skills/` one level deep, so keep each skill folder directly under the skills root.

### Suggested first prompt

```text
Use the game-design skill. This is a vibe-coded [scuba / excavator / city / physics] demo.
Run game-loop-design before adding features or polish. Produce the 9-point loop spec,
then implement the loop systems.
```

## How to use the suite

1. Start with [`game-design`](skills/game-design/SKILL.md). It classifies the project: new prototype, existing vibe-coded demo, retention/fun audit, or feature addition.
2. Run [`game-loop-design`](skills/game-loop-design/SKILL.md) before writing gameplay code, adding content, or doing a visual pass.
3. Fill [`skills/game-loop-design/templates/game-loop-spec.md`](skills/game-loop-design/templates/game-loop-spec.md).
4. Use [`skills/game-loop-design/references/case-studies.md`](skills/game-loop-design/references/case-studies.md) when you need a benchmark or a retrofit pattern.
5. After the loop is specified, apply the remaining `game-design` pillar checklists, then implement loop systems before extra content or polish.

## Attribution

The Game Loop Design skill is synthesized from Jake Steinerman ([@jasteinerman](https://x.com/jasteinerman)) and his article [*Your Vibe-Coded Game Looks Great. Nobody's Gonna Play It.*](https://x.com/jasteinerman/status/2137911043787468819), including the embedded agent prompt. The article is the source for the nested-loop model, the eight loop components, the nine required design outputs, and the non-negotiable implementation rules.

This repository packages that material as Agent Skills. It is not an official publication by the author.

## Layout

```text
game-design-skills/
├── README.md
└── skills/
    ├── game-design/
    │   └── SKILL.md
    └── game-loop-design/
        ├── SKILL.md
        ├── references/
        │   └── case-studies.md
        └── templates/
            └── game-loop-spec.md
```
