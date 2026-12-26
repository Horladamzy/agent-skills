# agent-skills

Reusable AI agent skills for high-craft UI design and interactive micro-interactions.

## Available Skills

| Skill | Description | Source |
| --- | --- | --- |
| [`ui-microinteractions`](./skills/ui-microinteractions/SKILL.md) | 20 named high-craft UI transitions and micro-interactions (spring curves, blur crossfades, SVG metaball gooey filter, digit reels, skeleton reveal, toast stacking, etc.) with CSS/SVG/JS recipes and a live interactive showcase. | Inspired by `@leohartman.ai` |
| [`ui-visual-craft`](./skills/ui-visual-craft/SKILL.md) | 6 concrete visual design pillars that replace vague "make it modern" prompts: visual hierarchy, 8-point grid, strict 4-size type scale, full-bleed hero imagery, layered glassmorphism, and ambient lighting. | Inspired by `@claude` UI polish workflow |

## Interactive Showcase

Open [`skills/ui-microinteractions/examples/micro_interactions_showcase.html`](./skills/ui-microinteractions/examples/micro_interactions_showcase.html) directly in any browser to try all 20 micro-interactions live with category filters, **Replay All**, light/dark OS theme sync, and copyable prompt snippets.

## Installation

### Antigravity (Global — all conversations & projects)

Copy the skill folder(s) into `~/.gemini/config/skills/`:

```bash
git clone https://github.com/Horladamzy/agent-skills.git
cp -R agent-skills/skills/ui-microinteractions ~/.gemini/config/skills/
cp -R agent-skills/skills/ui-visual-craft ~/.gemini/config/skills/
```

### Antigravity (Project-specific)

Copy into `.agents/skills/` at the root of your repository to share with your team:

```bash
mkdir -p .agents/skills
cp -R agent-skills/skills/ui-microinteractions .agents/skills/
cp -R agent-skills/skills/ui-visual-craft .agents/skills/
```

### Other Agent Harnesses

Each skill directory contains a standard `SKILL.md` (YAML frontmatter `name` + `description` and concise instructions) with progressive-disclosure reference files under `references/`, so they can be dropped into any `skills/` directory that supports the `SKILL.md` convention (e.g., `~/.claude/skills/`).
