# Prompt Library

Andy's collection of reusable prompts — managed by Carrie.

## Structure

| Directory | What's In It |
|-----------|-------------|
| `ai-tools/` | Prompts for AI platforms (Claude, ChatGPT, Midjourney, voice agents) |
| `business/` | Business process templates (onboarding, planning, briefs, sales) |
| `eos/` | EOS-specific prompts (rock-setting, IDS, L10, scorecard) |
| `projects/` | Project-specific prompts |
| `staging/` | Experimental / uncategorized — promoted to categories after 5+ uses |

## Prompt Format

Every prompt file uses frontmatter:

```yaml
---
name: Descriptive Name
tags: [tag1, tag2]
created: YYYY-MM-DD
last_used: YYYY-MM-DD
use_count: N
---
```

## Usage

Managed via Carrie (`/carrie prompt save`, `/carrie prompt find [query]`).
