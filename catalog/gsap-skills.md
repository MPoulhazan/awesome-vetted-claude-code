# GSAP Skills

> Official GSAP agent skills - core API, timelines, ScrollTrigger, plugins, React/Vue/Svelte and performance, as plain SKILL.md files.

**Verdict: 🟢 Adopt** · Overall **4.5/5** · [greensock/gsap-skills](https://github.com/greensock/gsap-skills) · [Website](https://gsap.com)

Official, instruction-only, no scripts. The default if a project animates with GSAP.

## Scores

| Usefulness | Security | Maturity | Cost |
|---|---|---|---|
| 4/5 | 5/5 | 4/5 | 5/5 |

## What problem it solves

Agents still write outdated GSAP (Club tokens, private registry, no cleanup in React). These eight skills teach the current API and patterns.

## Security

| Runs code | Hooks | Network | Background process |
|---|---|---|---|
| No | No | No network | No |

**What leaves your machine:** Nothing.

Markdown skills plus framework examples under examples/; no scripts in the skills. The gsap library itself had one old advisory (CVE-2020-28478, prototype pollution, fixed in 3.6.0), irrelevant for current versions.

### Advisories

None published in the GitHub Advisory Database as of the last refresh.

## Install

Recommended scope: Per project (`.claude/`)

```
npx skills add https://github.com/greensock/gsap-skills
/plugin marketplace add greensock/gsap-skills
```

Install it only in projects that actually use GSAP. Eight skills, so expect some trigger overlap between them.

## Claims

| Claim | Independent | Source |
|---|---|---|
| gsap-core scored 19/20 on Tessl's skill review; gsap-plugins passed its Snyk scan. | Yes | [link](https://tessl.io/registry/skills/github/greensock/gsap-skills/gsap-core/review) |

## Facts

- **Category:** Skills
- **License:** MIT - The skills are MIT. The gsap library they recommend is free (all plugins included since the Webflow acquisition) but under GreenSock's own no-charge license, not an OSI license.
- **Maintainer:** official
- **Stars:** 20.3k · last push 2026-07-29
- **Overlaps with:** motion, anime-js - pick one
- **Tags:** animation, gsap, scrolltrigger, react, official
- **Last reviewed:** 2026-12-09

## Sources

- https://github.com/greensock/gsap-skills
- https://tessl.io/registry/skills/github/greensock/gsap-skills/gsap-core/review
- https://github.com/advisories/GHSA-6g8v-hpgw-h2v7

---
[Back to the catalog](../README.md) · [Edit this entry](https://github.com/MPoulhazan/awesome-vetted-claude-code/edit/main/data/gsap-skills.yaml)
