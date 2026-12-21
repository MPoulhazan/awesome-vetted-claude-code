# unslop (UI)

> Skill that finds what makes a vibecoded UI look AI-generated and fixes the screen pass by pass, with its own token and effect references.

**Verdict: 🔵 Trial** · Overall **4/5** · [heydamir/unslop](https://github.com/heydamir/unslop)

Strong on redesigning an existing screen, light footprint. Young, one main author, CC BY licence.

## Scores

| Usefulness | Security | Maturity | Cost |
|---|---|---|---|
| 4/5 | 4/5 | 3/5 | 5/5 |

## What problem it solves

Generated screens share the same gradients, cards and eyebrows. /unslop audits an existing page and redesigns it so it has a character of its own.

## Security

| Runs code | Hooks | Network | Background process |
|---|---|---|---|
| Yes | No | Sends data to a third party | No |

**What leaves your machine:** Nothing by itself. snapshot.mjs loads the URL you give it and fetches that page's stylesheets.

Three optional Node scripts. snapshot.mjs saves a page (local file or URL) through Playwright; story.mjs serves frames on a 127.0.0.1 port while it records, then encodes with FFmpeg. No hooks, no install script, no telemetry.

### Advisories

None published in the GitHub Advisory Database as of the last refresh.

## Install

Recommended scope: User-wide (`~/.claude`)

```
claude plugin marketplace add heydamir/unslop
claude plugin install unslop@heydamir
```

Many unrelated "unslop" skills exist (writing, code review); check the author is heydamir. Snapshots and story videos need Playwright with Chromium, and FFmpeg for video.

## Facts

- **Category:** Skills
- **License:** CC-BY-4.0 - A content licence, not a code licence. Commercial use is fine, but you must credit the author and link the repository.
- **Maintainer:** individual
- **Stars:** 32.5k · last push 2026-12-18
- **Overlaps with:** hallmark, anthropic-skills - pick one
- **Tags:** design, anti-ai-slop, redesign, ui-review
- **Last reviewed:** 2026-12-09

## Sources

- https://github.com/heydamir/unslop
- https://awesomeclaude.ai/unslop
- https://osrepos.com/repo/heydamir-unslop

---
[Back to the catalog](../README.md) · [Edit this entry](https://github.com/MPoulhazan/awesome-vetted-claude-code/edit/main/data/unslop.yaml)
