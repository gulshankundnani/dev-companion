---
name: decision
description: Reach a lasting, optimal decision on any topic - understand it (what, why, which, how, who, when), research proven facts and past learnings, weigh options, assess risks, forecast, and loop on self-assessment until the decision passes. Use for "decide", "should we", "choose between", "best long-term option", "risk assessment", or high-stakes choices.
---

# Decision

Goal: the option that best fits the real need, holds up over time, and survives its own critique, with honest confidence.
Depth follows the stakes: reversible and small → quick pass (~15 lines); costly, long-lasting, hard to undo, or touching schema, many tenants or users, money or security → full pass.
**Every pass, even quick**: search before deciding (Grep the topic in project memory, `Docs/`, `decisions.md`, `lessons.md`, and the code it affects), and check the one fact the decision hinges on. Never decide from the context window alone when the repo can be searched.
For generating ideas, `brainstorm`; this skill decides among them rigorously.

## 1. Understand the topic (5W1H)
| Question | Answer it with |
|---|---|
| **What** | The problem, scope, what is out of scope, what "done" looks like |
| **Why** | The goal and its value; ask "why" until you reach the root need (often 3-5 levels) |
| **Who** | Who decides, who uses it, who is affected, who builds and maintains it |
| **Which** | Which options, constraints and criteria apply; which are hard limits |
| **How** | How it would work, how success is measured, what resources exist |
| **When** | Deadline, time horizon, when it must last until |

List the unknowns. Ask only blocking questions (at most 3, each with a default); otherwise record assumptions.

## 2. Evidence: past learnings and proven facts
- **Past learnings first**: `decisions.md` (decided before?), `lessons.md` (what failed), `changes.md` (similar work), git history, earlier conversation.
- **Facts**: `tech-research` for technical facts, built-in `deep-research` for broad or non-technical topics, `analyst` for data, measurements and statistics.
- **Grade each claim**:
  - **Proven**: measured here, tested, or from official primary sources.
  - **Supported**: several reliable independent sources agree.
  - **Assumed**: say so, plus how to verify it.

  A critical criterion may not rest on an assumption: verify it, or flag it as the decision's main risk.
- Look for evidence *against* the leading option, not only for it.

## 3. Options and criteria
- Options from `brainstorm` (or 3-5 real alternatives, including "do nothing" and "minimal").
- Weighted criteria from step 1. Always weigh durability: maintainability, scalability, lock-in, team skills, and total cost over 1-3 years.
- Score with numbers and show the arithmetic; the score informs, it does not decide.

## 4. Risk assessment
| Risk | Likelihood 1-5 | Impact 1-5 | Score | Mitigation | Owner | Early warning |
|---|---|---|---|---|---|---|

Cover technical, data, security, people and skills, cost, schedule, compliance and vendor risks. Top risks must be mitigated or explicitly accepted.

## 5. Forecast
- **Horizons**: now, ~6 months, 2-3 years: does each finalist still fit?
- **Scenarios**: likely, best and worst case, with ranges rather than single numbers.
- **Pre-mortem**: "it failed a year later: why?"
- **Sensitivity**: which assumption, if wrong, flips the choice?
- **Reversibility**: a two-way door (easy undo) can be decided fast; a one-way door needs the full pass.

## 6. Self-assessment loop
Draft the decision, then test it against every check. A failed check goes back to the step that fixes it. Repeat up to 3 rounds and log each: `Round n: failed <check> -> changed <what>`.
1. **Real need**: it answers the root "why", not the first stated solution.
2. **Evidence**: every critical claim is Proven or Supported, or is flagged.
3. **Steelman**: the runner-up argued at its best still loses, and the reason is stated.
4. **Bias check**: anchoring on the first idea, sunk cost, confirmation (disconfirming evidence was searched for), recency, overconfidence (ranges given), status quo or novelty bias.
5. **Risks**: the top risks are mitigated or accepted, with owners.
6. **Robust**: it still holds in the worst case and if the key assumption flips, or a fallback exists.
7. **Lasting**: still right in 2-3 years, with a known exit cost.
8. **People**: feasible for the team, acceptable to who decides and who is affected.
9. **Simplest sufficient**: no simpler option meets the need.

Stop when all checks pass, or when the remaining gaps need information only the user has: then ask, naming what each answer would change.

## 7. Decision record
- **Decision** in one sentence, and **confidence** (high, medium or low, with why).
- **Context**: the 5W1H in 3-5 lines.
- **Options considered**, and why each lost.
- **Evidence**: key facts with grades and sources.
- **Top 3 risks** and their mitigations; **forecast** summary.
- **Self-assessment**: the rounds run, and the checks that needed changes.
- **First steps**, and **review**: a date or the signals that would reopen the decision.

Once the user agrees, save it to `decisions.md`. At the review date, compare the outcome with the forecast and record the lesson (`learning-loop`).

**Quick-pass output (always include)**: decision and confidence; evidence, one line each, graded Proven, Supported or Assumed; top 3 risks with mitigations; runner-up and when it wins; `Self-check: <n> round(s); changed after <checks>` (or "all 9 passed first round"); first steps; revisit if.

## Rules
- Never present an assumption as a fact, or round confidence up.
- Show the full tables only on the full pass; the quick pass keeps the same thinking with the short output above.
