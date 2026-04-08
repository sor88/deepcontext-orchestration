# Deepcontext operations reference

Use this reference when the task is not a one-shot search and needs orchestration decisions.

## 1. Execution mode selection

Choose the lightest mode that preserves correctness.

### Direct in current session
Use when:
- repo is already indexed
- 1-3 searches are enough
- no delayed follow-up is needed
- the result can be answered in one turn

Typical flow:
1. check status
2. search
3. read returned files
4. answer

### Background follow-up with cron
Use when:
- indexing starts now but may finish later
- the user wants "check back when ready" behavior
- exact delayed follow-up is useful
- you want to avoid manual re-checks

Typical flow:
1. start indexing
2. create one-shot cron follow-up
3. follow-up checks indexing status
4. if indexed, run search and send summary

Prefer cron over sleep loops or repeated polling.

### Subagent or isolated worker
Use when:
- repo exploration is larger than a quick search
- multiple search iterations are needed
- a local model can summarize findings cheaply
- you want the main assistant to stay clean and concise

Typical flow:
1. verify or start index
2. hand repo-analysis task to worker
3. worker performs several focused searches
4. worker returns compact findings

## 2. Model routing

Use model tiers deliberately.

### Local / cheaper model
Best for:
- first-pass summarization
- clustering search hits
- extracting entry points, files, symbols, and rough architecture
- converting raw MCP output into concise bullets

Good outputs from a cheaper model:
- top relevant files
- what each file seems responsible for
- likely execution path
- open questions that need stronger review

### Stronger / premium model
Best for:
- architecture judgment
- tradeoff analysis
- migration strategies
- high-confidence recommendations
- user-facing synthesis where nuance matters

Rule of thumb:
- use deepcontext + local model for discovery
- use the stronger model for decisions

## 3. State to persist across background work

When orchestration spans multiple turns or delayed checks, persist a minimal state object.

Suggested shape:

```json
{
  "repo": "/absolute/path",
  "status": "pending_index|indexed|failed|stale",
  "startedAt": "2026-04-08T10:34:00Z",
  "lastCheckedAt": "2026-04-08T10:40:00Z",
  "logFile": "background-indexing-example.log",
  "reindex": false,
  "searchPlan": [
    "authentication middleware",
    "session handling",
    "route protection"
  ],
  "summary": {
    "topFiles": [],
    "findings": [],
    "risks": [],
    "gaps": []
  }
}
```

Keep the state tiny. It is a control record, not a full report.

## 4. Search planning pattern

Do not fire one vague search and stop.

Use a small search plan:
1. entry-point search
2. implementation search
3. dependency or side-effect search

Example for authentication:
1. `authentication middleware`
2. `jwt session callback`
3. `protected api route`

Example for billing:
1. `stripe webhook handler`
2. `subscription state update`
3. `billing access check`

After each search:
- inspect returned files
- decide whether another focused query is needed
- read source files directly before concluding

## 5. Completion criteria

A deepcontext background task is done only when all of these are true:
1. indexing is confirmed available, or the repo was already indexed
2. at least one focused search returned relevant results
3. the findings were distilled into a compact summary
4. the final handoff names concrete files and next steps

## 6. Practical handoff format

When returning results to the main assistant, prefer this shape:

```text
Repo: /absolute/path
Index: reused existing index
Queries run:
- authentication middleware
- jwt session callback

Top files:
- middleware.ts
- lib/auth.ts
- app/api/auth/[...nextauth]/route.ts

Findings:
- Middleware allows /auth and /api paths, protects page routes by token presence.
- Session id is copied from JWT token into session.user.
- NextAuth route is delegated through app router route handlers.

Risks / gaps:
- Authorization policy beyond authentication still unclear.
- Need direct read of middleware.ts and lib/auth.ts for role checks.
```

This is small enough for reasoning, but concrete enough to act on.

## 7. When not to use deepcontext orchestration

Do not reach for this flow when:
- a plain `read` of one or two files is enough
- exact symbol lookup via grep is the primary need
- the repo is tiny and the user needs an immediate one-off answer
- indexing cost outweighs likely benefit

In those cases, simpler tooling is better.
