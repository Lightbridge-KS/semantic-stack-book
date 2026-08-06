# The Semantic Stack

*Principles and Primitives for Engineering with AI Agents.*

**Read online:** <https://semantic-stack-lightbridge.netlify.app>

The machinery of software-making has grown a new layer. A human no longer only
translates requirements into code — they author *semantic context* in collaboration
with an AI agent, steer that agent through the mechanisms a harness provides, and
the collaboration produces code, documents, protocols, and more context. This book
names the components of that machinery — the **semantic stack** — and argues one
thesis: the durable principles of programming survive the agentic era, transposed
into new primitives. SSOT becomes canonical homes and proxies; dependency inversion
becomes owning the context; DRY becomes decisions-not-competence; deep modules
become skills.

Written for two audiences on one surface: humans who engineer with AI agents, and
the agents themselves.

## Build

A [Quarto](https://quarto.org) book.

```bash
quarto preview   # live-reload while reading/writing
quarto render    # build to _book/
```

## Structure

- `contents/` — chapters, one folder per part
- `assets/theme.scss` — the book's reading theme
- `docs/` — repo memory: vision, progress tracker, decision log
