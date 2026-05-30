# MCP vs Plain API

An interactive explainer that teaches the difference between calling external services via plain bash/API and via MCP tools — with side-by-side code examples and a quiz.

## What's inside

- **4 real scenarios:** GitHub, Postgres, Filesystem, Slack — each shown both ways
- **Comparison table** covering discovery, auth, error handling, reuse, and setup cost
- **Interactive quiz** — 4 questions that test the when-to-use-which judgment

## Run it

Just open `index.html` in a browser. No build step, no dependencies.

```bash
open index.html
```

## Who it's for

Engineers who have heard of MCP but aren't sure when it actually beats a bash command. The answer isn't "always use MCP" — it's a tradeoff that depends on whether the workflow is one-off or recurring, whether credentials need isolation, and whether you want structured output or raw text.

## The one-line summary

> **Bash for one-off tasks. MCP for recurring workflows where you want auth isolation, structured responses, and a consistent interface.**
