---
name: deepcontext-orchestrator
description: Orchestrate deepcontext MCP for asynchronous codebase indexing, status checks, semantic search, and result handoff to reasoning models. Use when a task needs deepcontext on a repo, when indexing must run in the background, when search results should be summarized before returning to the main assistant, or when a cheaper local model should do the first-pass analysis of retrieved code context.
---

# Deepcontext Orchestrator

Use this skill to turn `deepcontext` from a raw MCP into a reliable workflow.

Prefer this skill when the job is bigger than a one-off `search_codebase` call, especially when any of these are true:
- the codebase may not be indexed yet
- indexing will take time and should continue in the background
- multiple searches are needed before forming an answer
- a local model can do first-pass summarization to save premium-model budget
- the user wants a reusable repo-analysis pipeline rather than a single answer

## Quick decision

- **One quick search on an already indexed repo**: call `deepcontext.search_codebase` directly.
- **New repo or uncertain index state**: check status first, then start indexing if needed.
- **Long indexing run**: hand off to background work and report how to check completion.
- **Need synthesis over several search hits**: let a cheaper local model summarize first, then return the distilled findings to the main assistant.

## Workflow

### 1. Resolve the repo path

Always use an absolute path.

Examples:
- `/opt/taskboard`
- `/home/user/project`

Do not pass relative paths like `.` or `../repo`.

### 2. Check indexing status first

Before indexing or searching, inspect current state.

Use:
```bash
mcporter call deepcontext.get_indexing_status --args '{"codebase_path":"/absolute/path"}' --output json
```

Interpretation:
- repo appears in status -> safe to search
- repo missing -> not indexed yet, or indexing has not finished/registered
- status output is stale or suspicious -> consider reindexing only if there is evidence of drift

### 3. Start indexing only when needed

Use indexing for new repos or when the existing index is clearly stale.

Use:
```bash
mcporter call deepcontext.index_codebase --args '{"codebase_path":"/absolute/path"}' --output json
```

Important behavior:
- indexing is asynchronous
- deepcontext may report `Background Indexing Started`
- immediate `search_codebase` can still fail until the index is registered
- immediate status checks may lag behind the actual start

Treat indexing as a job, not a blocking call.

### 4. Track the indexing job

When indexing is asynchronous, keep the run observable.

Capture:
- absolute repo path
- start time
- whether this is a fresh index or reindex
- any log filename returned by deepcontext

Preferred control flow:
1. start indexing
2. tell the user it is running in background
3. if continued follow-up is needed, use `cron` for a later check instead of sleep loops
4. poll only on demand or when verifying completion for the current task

Do not spam repeated status checks in a tight loop.

### 5. Search in focused batches

After indexing is available, search with narrow, implementation-focused queries.

Use:
```bash
mcporter call deepcontext.search_codebase --args '{"codebase_path":"/absolute/path","query":"authentication middleware","max_results":5}' --output json
```

Best practices:
- prefer multiple focused searches over one vague broad search
- keep `max_results` small, usually 3-5
- search for implementation terms, not abstract themes
- follow up with `read` on the returned files for precise understanding
- use grep/read for exact symbol lookup after discovery

Good query examples:
- `authentication middleware`
- `rate limit implementation`
- `billing webhook handler`
- `redis cache invalidation`
- `feature flag evaluation`

Weak query examples:
- `security`
- `app logic`
- `backend stuff`

### 6. Hand off summarization to a cheaper model when appropriate

When the search produces several useful chunks, prefer a two-stage pipeline:

1. `deepcontext` discovers relevant files/chunks
2. a cheaper local model summarizes findings, clusters related files, and highlights likely entry points
3. the main assistant uses that distilled output for final reasoning or user communication

Use local-model summarization when:
- results are mostly mechanical code reading
- you need a repo map or first-pass explanation
- you want to reduce premium-model usage

Reserve the stronger model for:
- architectural judgment
- tradeoff analysis
- high-quality final recommendations
- ambiguous situations where search hits conflict

### 7. Return distilled results, not raw dumps

Default output to the user or parent agent should include:
- what repo/path was searched
- whether the index was reused or newly created
- the top relevant files
- 3-7 bullet summary of findings
- unresolved gaps or follow-up searches needed

Avoid pasting huge raw MCP responses unless the user explicitly wants them.

## Recommended orchestration pattern

For reusable background workflows, separate responsibilities.
For execution-mode selection, model routing, lightweight state shape, and handoff format, read `references/operations.md`.

### Main assistant
- decide whether deepcontext is the right tool
- choose repo and search direction
- decide whether to escalate to a stronger model
- present final conclusions

### Background/worker run
- start or verify indexing
- wait until indexing is available when needed
- execute focused searches
- gather top results
- optionally summarize with a local model
- return compact findings

Good implementations:
- isolated `agentTurn` cron jobs for delayed follow-up
- subagent runs for heavier repo analysis
- local-model summarization in a child session when the work is mostly extraction and compression

Default recommendation:
- use direct current-session execution for quick indexed searches
- use cron when indexing has to finish later
- use a worker/subagent when search and summarization become multi-step

## Failure handling

### `Codebase not found or not indexed`
Meaning:
- repo is not indexed yet, or
- indexing has not finished/registered

Action:
- check status
- if missing, start indexing
- do not assume search is broken

### Background indexing starts but status stays unchanged
Meaning:
- registration lag, failed indexing, or log path ambiguity

Action:
- re-check status later
- inspect returned log file if available
- avoid repeated reindex unless there is evidence the prior run failed

### Search results are weak or noisy
Action:
- narrow the query
- run 2-3 focused searches
- read the returned files directly
- use grep for exact symbols/contracts

### Need to clear stale data
Use `clear_index` only with care.
It is destructive and should usually be a deliberate maintenance step, not the first response to weak search quality.

## Minimal command set

Check status:
```bash
mcporter call deepcontext.get_indexing_status --args '{"codebase_path":"/absolute/path"}' --output json
```

Start index:
```bash
mcporter call deepcontext.index_codebase --args '{"codebase_path":"/absolute/path"}' --output json
```

Search:
```bash
mcporter call deepcontext.search_codebase --args '{"codebase_path":"/absolute/path","query":"your focused query","max_results":5}' --output json
```

Clear index:
```bash
mcporter call deepcontext.clear_index --args '{"codebase_path":"/absolute/path"}' --output json
```

## Notes

Current known behavior from testing:
- `deepcontext` is available as a local `mcporter` server
- indexed repos can be searched successfully
- fresh indexing runs start in background mode
- immediate status/search after starting a fresh index may not reflect completion yet
- this makes background orchestration worthwhile

## Reference

For the first real-world operating pattern, read `references/minimal-workflow.md`.
For execution-mode and state-management guidance, read `references/operations.md`.
For reusable delegation text, read `references/worker-prompt-template.md`.

If building a richer automation layer around this skill, keep state external to the model when possible:
- indexed repo path
- last known status
- last indexing start time
- log filename
- summary artifact from local-model pass

That makes the workflow resilient across sessions and cheaper to resume.
