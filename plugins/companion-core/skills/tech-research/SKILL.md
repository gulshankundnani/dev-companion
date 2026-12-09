---
name: tech-research
description: Technical research with checked sources - libraries and packages, version compatibility, official docs, API specs, GitHub examples, error research, framework comparison, security advisories - summarised as a short actionable report. Use for "research", "which library", "is X compatible with", "compare frameworks", "how do others implement".
---

# Tech research

Goal: a decision-ready answer from reliable sources, with the fewest fetches.

## 1. Frame the question
- One line: what must be decided, for which stack and versions (read them from the `.csproj`/`packages.config`/`package.json`, not memory), and the constraints (license, .NET Framework vs .NET, offline, budget).
- Check memory first: `decisions.md`, `lessons.md`, `reuse-catalog.md`. It may already be decided or already exist in the codebase.

## 2. Sources, in order of trust
1. Official docs, release notes, changelogs, API references, migration guides.
2. The package's repository: README, issues (search the exact error), releases, last commit date, open-issue count.
3. Package registries (NuGet, npm): versions, target frameworks, downloads, dependencies, deprecation notices.
4. Security advisories (GitHub Advisory Database, NVD/CVE, `dotnet list package --vulnerable`, `npm audit`).
5. Community answers and blogs: only to find leads, then confirm in 1-3.

## 3. Fetch efficiently
- Search with exact terms: package name, version, exact error text in quotes.
- Fetch a page only when the search snippet isn't enough; ask for the specific fact, not the whole page.
- Several independent lookups: run them in parallel. Broad, multi-source topics: the built-in `deep-research` skill.
- Code examples: prefer the library's own samples and tests; check that the example matches your version.

## 4. Verify
- Every claim that decides the outcome gets a source link and the version it applies to.
- **Check deciding facts live (required step)**: licence terms, security advisories, version and framework support, end-of-life dates. Before writing the report, run a WebSearch (and WebFetch when available) for each one, in parallel, and cite the result. Memory is not a source. Only when no web tool exists, label the fact **unverified** and don't base the recommendation on it alone.
- Check the date: docs for another major version, archived repos and old answers are traps.
- Facts, assumptions and opinions stay separate. Two sources disagree: say so and prefer the official one.
- Where cheap, prove it: install into a scratch project and compile or run a minimal sample.

## 5. Report
- **Gate before writing**: if any licence, advisory, support or compatibility fact in the draft comes from memory ("from my recollection", "I believe"), stop and search it now. A web tool being available means "unverified" is not an acceptable label.
- **Answer** in 1-2 lines.
- **Options** (when comparing): a table of fit, version support, license, maintenance (last release, issues), size, learning curve, risk.
- **Recommendation** and why; **caveats** (version pins, breaking changes, known issues).
- **Sources**: links with versions and dates.
- Keep it under ~40 lines unless asked for depth. Record the decision in `decisions.md` once agreed.

Never paste copyrighted docs at length: summarise and link.
