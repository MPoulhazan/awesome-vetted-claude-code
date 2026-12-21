# Astryx

> Meta's open-source React design system (150+ components, themes, templates) with a CLI and skill built for coding agents.

**Verdict: 🟡 Assess** · Overall **4/5** · [meta/astryx](https://github.com/meta/astryx) · [Website](https://astryx.atmeta.com)

Serious, well-tested and MIT, but pre-1.0 and opinionated (StyleX, its own prop names). Worth it for a new React app, not to retrofit an existing UI.

## Scores

| Usefulness | Security | Maturity | Cost |
|---|---|---|---|
| 4/5 | 4/5 | 3/5 | 5/5 |

## What problem it solves

Agents build UI from scratch and drift. Astryx gives them one command (astryx build, component, docs) to pick a template and read real props.

## Security

| Runs code | Hooks | Network | Background process |
|---|---|---|---|
| Yes | No | No network | No |

**What leaves your machine:** Nothing reported. The CLI says it tells you when a newer version is out, which implies a registry check.

Front-end library plus a local CLI. astryx init writes agent docs into the project (AGENTS.md / CLAUDE.md block, an astryx-project skill). The skill tells the agent to run npm i -g if the command is missing, so expect that prompt.

### Advisories

None published in the GitHub Advisory Database as of the last refresh.

## Install

Recommended scope: Project dependency

```
npm install @astryxdesign/core @astryxdesign/theme-neutral @stylexjs/stylex
npm install -D @astryxdesign/cli
npx @astryxdesign/cli init
/plugin marketplace add meta/astryx
```

The plugin only tells the agent to use the astryx command. A global CLI install (npm i -g @astryxdesign/cli) makes every agent on the machine reach for Astryx. Still 0.x and in public beta; charts are canary-only.

## Facts

- **Category:** UI libraries
- **License:** MIT
- **Maintainer:** company
- **Stars:** 36.9k · last push 2026-12-21 · latest release v0.7.31
- **Overlaps with:** shadcn-ui, magic-ui, hallmark - pick one
- **Tags:** react, design-system, stylex, cli, agent-ready
- **Last reviewed:** 2026-12-09

## Sources

- https://github.com/meta/astryx
- https://www.npmjs.com/package/@astryxdesign/cli
- https://infoq.com/news/2026/09/meta-astryx-design-system

---
[Back to the catalog](../README.md) · [Edit this entry](https://github.com/MPoulhazan/awesome-vetted-claude-code/edit/main/data/astryx.yaml)
