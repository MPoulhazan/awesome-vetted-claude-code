# Vibe Kanban

> Kanban board that hands tasks to coding agents, each in its own worktree, and lets you review their diffs.

**Verdict: 🔴 Hold** · Overall **3/5** · [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban)

The maintainers announced it is sunsetting, and the last release dates from April 2026. Don't build a workflow on it.

> [!WARNING]
> **GHSA-6x2m-grfc-8m6f** (high): update to the fixed version or later.
> [!WARNING]
> **GHSA-rrhv-24wq-6q5j** (high): update to the fixed version or later.

## Scores

| Usefulness | Security | Maturity | Cost |
|---|---|---|---|
| 3/5 | 3/5 | 2/5 | 4/5 |

## What problem it solves

Planning and tracking many parallel agent tasks. Cards become agent runs you review and merge.

## Security

| Runs code | Hooks | Network | Background process |
|---|---|---|---|
| Yes | No | Opens a local port / proxy | Yes |

Runs a local web server and drives agents on your machine. Builds can include PostHog analytics when keys are set at build time.

**Red flags**

- Sunsetting - security fixes may stop.

### Advisories

| Advisory | Severity | Summary | Affected | Fixed in |
|---|---|---|---|---|
| [GHSA-6x2m-grfc-8m6f](https://github.com/BloopAI/vibe-kanban/security/advisories/GHSA-6x2m-grfc-8m6f) | ⚠ High | Local API: DNS rebinding lets a web page run commands on the machine _(auto-detected, not reviewed yet)_ | <= 0.1.46 | 0.1.47 |
| [GHSA-rrhv-24wq-6q5j](https://github.com/BloopAI/vibe-kanban/security/advisories/GHSA-rrhv-24wq-6q5j) | ⚠ High | Relay: unsigned relayed requests could manage paired devices and proxy to other paired hosts _(auto-detected, not reviewed yet)_ | >= 0.1.20, <= 0.1.46 | 0.1.47 |

## Install

Recommended scope: User-wide (`~/.claude`)

```
npx vibe-kanban
```

## Facts

- **Category:** CLIs and local services
- **License:** Apache-2.0
- **Maintainer:** company
- **Stars:** 28.9k · last push 2026-11-30 · latest release v0.1.47.1795936102
- **Overlaps with:** claude-squad, opcode - pick one
- **Tags:** kanban, multi-agent, orchestration
- **Last reviewed:** 2026-10-21

## Sources

- https://github.com/BloopAI/vibe-kanban

---
[Back to the catalog](../README.md) · [Edit this entry](https://github.com/MPoulhazan/awesome-vetted-claude-code/edit/main/data/vibe-kanban.yaml)
