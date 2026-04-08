# deepcontext-orchestration

A small open-source skill/repo for orchestrating `deepcontext` MCP in practical agent workflows.

This project focuses on the awkward real-world parts around `deepcontext`:
- asynchronous indexing
- delayed search readiness
- deciding when to use current-session execution vs background follow-up
- handing first-pass summarization to a cheaper local model
- returning compact, reusable findings instead of raw MCP dumps

## What this is

This repository is an instruction and workflow layer.

It is **not**:
- a replacement for `deepcontext`
- a standalone daemon
- a custom MCP server

It is a practical orchestration pattern for agents that already have access to:
- `deepcontext`
- `mcporter`
- optional worker/subagent execution
- optional local models for cheaper summarization

## Repository layout

```text
skill/
  SKILL.md
  references/
    operations.md
    minimal-workflow.md
    worker-prompt-template.md
```

## Included pieces

### `skill/SKILL.md`
Core skill instructions:
- when to use the skill
- how to think about indexing vs search
- how to structure multi-step deepcontext runs
- how to return concise findings

### `skill/references/operations.md`
Operational guidance:
- execution mode selection
- model routing
- lightweight persisted state shape
- handoff format
- when not to use this orchestration layer

### `skill/references/minimal-workflow.md`
First practical workflow:
- check index state
- start background indexing if needed
- run a small focused search plan
- read top files directly
- summarize with the right model tier

### `skill/references/worker-prompt-template.md`
Reusable prompt text for:
- workers
- subagents
- isolated follow-up runs

## Why this exists

`deepcontext` is useful, but in practice there is an orchestration gap:
- indexing is asynchronous
- readiness may lag
- search alone is not enough without source verification
- premium models are often wasted on mechanical first-pass compression

This repo captures a lightweight, repeatable way to handle that.

## Design principles

- keep search focused and small
- treat indexing as a job, not a blocking request
- prefer observability over guesswork
- use local/cheap models for compression, stronger models for judgment
- return compact summaries with concrete files and next steps

## Intended users

This may be useful if you are:
- building agent workflows on top of MCP tools
- using `deepcontext` for repo exploration
- trying to reduce premium-model usage
- designing background analysis pipelines for codebases

## Known limitations

- this repo does not persist job state for you
- this repo does not ship automation scripts yet
- background indexing behavior depends on the underlying `deepcontext` implementation
- status and search readiness may not update instantly after a new index starts

## Safety and privacy

This repository intentionally avoids:
- API keys
- private hostnames
- machine-specific secrets
- personal project details beyond generic examples

Before publishing your own variant, re-check examples and paths for private data.

## Suggested next steps

If you want to evolve this repo further, the next practical additions would be:
1. a tiny helper script or prompt macro to build worker prompts from parameters
2. a simple JSON state file format for background tasks
3. example cron/subagent task definitions
4. a couple of real usage transcripts

## License

Choose a license before publishing, for example MIT or Apache-2.0.
