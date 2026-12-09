---
name: debugging
description: Debug systematically - reproduce, read the error or stack trace, isolate, find the root cause, fix with a failing test first, check for regressions. Use for bugs, exceptions, errors, stack traces, crashes, wrong output, "not working", "fails", "broken".
---

# Debugging

Goal: fix the cause, not the symptom, in the fewest steps, with proof.

## 1. Pin down the symptom
- Expected vs actual, exact error text, where (page, endpoint, job), since when, for whom (all users, one role, one school, one browser).
- What changed recently: `git log --since=<date> -- <area>`, deploys, config, data, package versions.
- Check `lessons.md` and `changes.md` for the same symptom first.

## 2. Reproduce
- Smallest reliable repro: input, user/role, data row, steps. Write it down; it becomes the test.
- Can't reproduce: compare environments (config, data, versions, culture/timezone, browser), and ask for logs or a screenshot instead of guessing.

## 3. Read the evidence (cheaply)
- **Stack trace**: start at the first frame in *your* code, not the framework's; read the inner exception; note the line and the values involved.
- **Logs**: grep for the error, request ID or timestamp with a few lines of context; never read whole log files.
- **Browser**: console errors, the failing network request (status, payload, response), and which script and line threw.
- **SQL**: run the exact query with the exact parameters; check row counts, NULLs, duplicates, implicit conversions, and the plan for slow or timing-out queries.
- Common .NET errors: NullReference (what was null and why it was allowed to be), InvalidOperation in LINQ (`Single`/`First` on empty or many), timeouts (query, lock, pool), deadlocks, serialization, culture-dependent parsing, EF tracking and lazy loading.

## 4. Isolate
- One hypothesis at a time, with a test that can disprove it. Write down what each test ruled out.
- Bisect: last good vs first bad (commit, data, input size, config). `git bisect` for regressions with a known good commit.
- Shrink the input until the failure disappears; the last thing removed points at the cause.

## 5. Fix
- Root cause in one sentence before editing: "X happens because Y when Z".
- Failing test first (see `testing-expert`), then the smallest fix at the cause. Also check the same pattern elsewhere (`find`, LSP references).
- Never swallow exceptions, add blind retries, or widen catch blocks to make a symptom disappear.

## 6. Verify and record
- Repro passes, related tests pass, and the original scenario works end to end.
- Report: cause, fix, test added, what else was checked.
- Non-obvious cause or trap → `lessons.md`. A fix that changes behaviour → `changes.md`.

Hand off: hard data or pattern questions → `analyst`; slow queries → `sql-expert`; script or popup problems → `web-frontend-expert`.
