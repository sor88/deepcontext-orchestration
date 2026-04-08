# Deepcontext worker prompt template

Use this template when delegating repo analysis to a worker, subagent, or isolated follow-up run.

## Generic template

```text
Analyze repo <ABSOLUTE_REPO_PATH> with deepcontext.

Topic:
<TOPIC_OR_QUESTION>

Required workflow:
1. Check whether the repo is already indexed with deepcontext.
2. If it is not indexed, start background indexing and stop after reporting:
   - indexing was started
   - repo path
   - any returned log filename
   - that search is deferred until indexing is available
3. If it is indexed, run up to 3 focused deepcontext searches relevant to the topic.
4. Read the most relevant returned files directly before concluding.
5. Return a compact summary in this exact structure:

Repo: <path>
Index: <reused existing index | started background indexing | indexing status unclear>
Queries:
- ...
- ...
- ...
Top files:
- ...
- ...
- ...
Findings:
- ...
- ...
- ...
Risks or gaps:
- ...
- ...
Next step:
- ...

Constraints:
- Use absolute paths only.
- Do not run more than 3 search queries.
- Keep max_results small, usually 3-5.
- Do not dump raw MCP output unless necessary.
- Prefer focused implementation queries over abstract ones.
- If the work is mostly summarization, use a cheaper/local model for first-pass compression when available.
- If indexing is not ready, do not fake conclusions from search.
```

## Example: architecture discovery

```text
Analyze repo /opt/taskboard with deepcontext.

Topic:
How authentication and route protection are implemented.

Required workflow:
1. Check whether the repo is already indexed with deepcontext.
2. If it is not indexed, start background indexing and stop after reporting:
   - indexing was started
   - repo path
   - any returned log filename
   - that search is deferred until indexing is available
3. If it is indexed, run up to 3 focused deepcontext searches relevant to the topic.
4. Read the most relevant returned files directly before concluding.
5. Return a compact summary in this exact structure:

Repo: <path>
Index: <reused existing index | started background indexing | indexing status unclear>
Queries:
- ...
- ...
- ...
Top files:
- ...
- ...
- ...
Findings:
- ...
- ...
- ...
Risks or gaps:
- ...
- ...
Next step:
- ...

Constraints:
- Use absolute paths only.
- Do not run more than 3 search queries.
- Keep max_results small, usually 3-5.
- Do not dump raw MCP output unless necessary.
- Prefer focused implementation queries over abstract ones.
- If the work is mostly summarization, use a cheaper/local model for first-pass compression when available.
- If indexing is not ready, do not fake conclusions from search.
```

## Example: bug-hunt support

```text
Analyze repo /absolute/path with deepcontext.

Topic:
Find the code path related to <BUG_OR_FAILURE_MODE>.

Required workflow:
1. Check whether the repo is already indexed with deepcontext.
2. If it is not indexed, start background indexing and stop after reporting:
   - indexing was started
   - repo path
   - any returned log filename
   - that search is deferred until indexing is available
3. If it is indexed, run up to 3 focused deepcontext searches relevant to the bug.
4. Read the most relevant returned files directly before concluding.
5. Return a compact summary in this exact structure:

Repo: <path>
Index: <reused existing index | started background indexing | indexing status unclear>
Queries:
- ...
- ...
- ...
Top files:
- ...
- ...
- ...
Findings:
- probable entry point
- likely failure path
- notable surrounding dependencies
Risks or gaps:
- ...
- ...
Next step:
- what should be inspected, reproduced, or patched next
```

## Usage note

Use this template as the default worker handoff.
Customize only:
- repo path
- topic
- search direction
- desired emphasis in findings/risks/next step

Keep the structure stable so results are easy to compare across runs.
