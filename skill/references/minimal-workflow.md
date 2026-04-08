# Minimal deepcontext workflow

Use this workflow for the first practical version. Keep it simple and observable.

## Goal

Analyze a repo with deepcontext without blocking the main assistant and without wasting premium-model budget.

## Default flow

### Phase 1. Decide whether deepcontext is worth it

Use deepcontext when:
- repo is medium or large
- the user asks for exploration, architecture, or pattern discovery
- multiple files are likely involved
- semantic search is more useful than direct file reading

Skip deepcontext when:
- one or two files are already known
- exact symbol lookup is enough
- the repo is tiny and fast manual reading is simpler

### Phase 2. Check index state

Run:
```bash
mcporter call deepcontext.get_indexing_status --args '{"codebase_path":"/absolute/path"}' --output json
```

If indexed:
- continue to Phase 4

If not indexed:
- continue to Phase 3

### Phase 3. Start background indexing

Run:
```bash
mcporter call deepcontext.index_codebase --args '{"codebase_path":"/absolute/path"}' --output json
```

Then do all of the following:
1. capture the repo path
2. capture the returned log filename if present
3. tell the user indexing is running in background
4. if follow-up is needed, schedule a one-shot cron check instead of waiting in chat

Recommended cron job behavior:
- check indexing status later
- if ready, run focused searches
- summarize findings
- send a compact result back

## Phase 4. Run a small search plan

Do not run a single vague search.
Use 2-3 focused queries.

Template:
1. entry point
2. implementation detail
3. dependency or side effect

Examples:
- auth:
  - `authentication middleware`
  - `jwt session callback`
  - `protected route handler`
- billing:
  - `stripe webhook handler`
  - `subscription update`
  - `billing access check`
- jobs:
  - `queue worker`
  - `job retry logic`
  - `scheduled task trigger`

Run:
```bash
mcporter call deepcontext.search_codebase --args '{"codebase_path":"/absolute/path","query":"focused query","max_results":5}' --output json
```

### Phase 5. Read the top files directly

Deepcontext is for discovery, not the final truth.

After each useful search:
- read the top files it returned
- verify the behavior in source
- use grep if exact symbols or contracts matter

### Phase 6. Summarize with the right model

If the output is mostly compression and organization:
- use a local or cheaper model

If the output needs judgment or design advice:
- use the stronger model for the final synthesis

Recommended split:
- local model: summarize search results into files, findings, gaps
- stronger model: produce recommendations, risks, tradeoffs

## Output format

Return findings in this shape:

```text
Repo: /absolute/path
Index: reused existing index | new background index started
Queries:
- query 1
- query 2
- query 3

Top files:
- path/a.ts
- path/b.ts
- path/c.ts

Findings:
- Bullet 1
- Bullet 2
- Bullet 3

Risks or gaps:
- Gap 1
- Gap 2

Next step:
- what should be read, changed, or verified next
```

## First practical implementation rule set

For now, keep the implementation conservative:
- no auto-reindex unless the existing index is clearly stale
- no repeated polling loops
- no giant result sets
- no raw MCP dumps unless explicitly requested
- no premium-model synthesis until useful search results exist

## Suggested operational prompt pattern

Use this pattern when delegating the work:

```text
Analyze repo /absolute/path with deepcontext.
1. Check whether the repo is indexed.
2. If not indexed, start background indexing and report that status.
3. If indexed, run up to 3 focused searches for: <topic>.
4. Read the most relevant returned files directly.
5. Return a compact summary with top files, findings, risks, and next steps.
6. Use a local model for first-pass summarization if the work is mostly compressing search results.
```

## What success looks like

A run is successful when:
- it does not block waiting pointlessly for indexing
- it names concrete files
- it produces concise findings instead of raw dumps
- it makes clear whether the repo was actually searchable yet
- it gives the next useful action
