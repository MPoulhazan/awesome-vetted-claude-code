# Hallmark

> Anti-AI-slop design skill for new pages - 50+ themes, 21 page structures, a slop linter and a rotation so builds don't converge.

**Verdict: 🔵 Trial** · Overall **3.8/5** · [Nutlope/hallmark](https://github.com/Nutlope/hallmark) · [Website](https://www.usehallmark.com)

The most complete design skill of its kind and clean code. Big context cost; use it for new pages, not on every UI task.

## Scores

| Usefulness | Security | Maturity | Cost |
|---|---|---|---|
| 4/5 | 4/5 | 3/5 | 4/5 |

## What problem it solves

Every model ships the same landing page. Hallmark asks for real material, deals a theme and layout, and checks the result against a floor of banned defaults.

## Security

| Runs code | Hooks | Network | Background process |
|---|---|---|---|
| Yes | No | Sends data to a third party | No |

**What leaves your machine:** Only if TOGETHER_API_KEY is set, image prompts go to api.together.xyz. Library photos are referenced from Wikimedia Commons. Without the key, nothing is sent.

Node scripts for linting (sloplint), theme rotation (writes .hallmark/log.json), screenshots via local headless Chrome, and opt-in image generation. The optional install-hook.mjs edits ~/.claude/settings.json (atomic write, removable) to run the linter after each edit with a 10 s timeout.

**Red flags**

- Made by Together AI and nudges toward its paid image API; opt-in only.

### Advisories

None published in the GitHub Advisory Database as of the last refresh.

## Install

Recommended scope: User-wide (`~/.claude`)

```
npx skills add nutlope/hallmark -g
/plugin marketplace add nutlope/hallmark
/plugin install hallmark@hallmark
```

Node 18+. Browser checks and screenshots need puppeteer-core and Chrome. install-hook.mjs is optional and adds a PostToolUse hook to settings.json; skip it unless you want the lint on every edit.

## Facts

- **Category:** Skills
- **License:** MIT
- **Maintainer:** company
- **Stars:** 71.8k · last push 2026-11-11
- **Overlaps with:** unslop, anthropic-skills, astryx - pick one
- **Tags:** design, anti-ai-slop, landing-page, themes, linter
- **Last reviewed:** 2026-12-09

## Sources

- https://github.com/Nutlope/hallmark
- https://www.usehallmark.com

---
[Back to the catalog](../README.md) · [Edit this entry](https://github.com/MPoulhazan/awesome-vetted-claude-code/edit/main/data/hallmark.yaml)
