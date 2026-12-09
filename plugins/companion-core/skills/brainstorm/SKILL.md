---
name: brainstorm
description: Brainstorm a topic to the best-suited solution - understand the requirement, recall project knowledge and past decisions, generate options, combine and calculate them, learn from past scenarios and forecast outcomes, then recommend one. Use for "brainstorm", "ideas for", "options for", "how could we", "what's the best way to", "think through".
---

# Brainstorm

Goal: one well-argued recommendation, reached by widening first and narrowing after. Depth follows the stakes: a quick topic gets ~10 lines; a design or business decision gets the full pass.

## 1. Understand the requirement
- Restate in one line: goal, who it's for, what "done" looks like.
- List constraints (time, budget, stack, people, compliance, performance) and non-goals.
- Separate the problem from the proposed solution: "we need X" often hides "we need Y, and X is one way".
- Ask only blocking questions, at most 3, each with a suggested default. Otherwise state assumptions and continue.

## 2. Gather knowledge and memory (cheapest first)
- Project memory if present: `decisions.md` (already decided?), `lessons.md` (what failed), `changes.md` (similar work), `reuse-catalog.md` / `graph.md` (what exists).
- Search map and code via `find`; history via `git log -S` / `git log -- <path>` for why things are as they are.
- Global preferences; what the user said earlier in this conversation.
- Outside knowledge (docs, web) only when the topic needs facts the project can't give. Separate facts from assumptions, and cite where each fact came from.

## 3. Possibilities and options (diverge)
- Generate 5-8 genuinely different options before judging any. Always include: do nothing / minimal, reuse or buy, the conventional approach, and one bold one.
- Widen with: invert the problem (how would it fail?), remove a constraint, an analogy from another domain, change the time or scale (10x users, 1 day), split or merge steps.
- Prune what breaks a hard constraint, in one line each.

## 4. Combinations and calculations
- Combine compatible options (quick fix now + proper fix later; A's data model with B's UI).
- Put numbers on what matters: effort (days), cost, run-time or query cost, tokens, users affected, risk. Show the arithmetic; run a scratch calculation or a query when a number decides the choice.
- Score the shortlist (3-4) on weighted criteria that come from step 1:

| Option | Value (w3) | Effort (w2) | Risk (w2) | Fit (w1) | Score |
|---|---|---|---|---|---|

  The score informs the choice; it doesn't replace judgment.

## 5. Past scenarios and forecast
- **Look back**: similar past cases in memory, history or known industry patterns. What worked, what failed and why.
- **Forecast** each finalist with likely, best and worst cases, plus second-order effects (maintenance, team load, data growth, cost over a year).
- **Pre-mortem**: "it's six months later and this failed: why?" Turn the top reasons into mitigations.
- **Sensitivity**: which assumption, if wrong, flips the choice? How reversible is each option?

## 6. Recommend
- **Recommendation**: one option (or a combination), in one sentence.
- **Why**: the 2-3 deciding reasons, with numbers.
- **Trade-offs accepted** and the runner-up, with when to choose it instead.
- **First steps**: 3-5, the first small enough to start today.
- **Revisit if**: the signals that would change the decision.
- Once the user agrees, record it in `decisions.md` (decision, why, date, alternatives rejected). Apply corrections via `learning-loop`.

## Rules
- Don't judge during step 3; don't keep options open after step 6.
- Show only steps that change the outcome. Skip a step with a one-line reason rather than padding it.
- High-stakes, costly or hard-to-undo choices: continue with `decision` (evidence grading, risk register, self-assessment loop).
- Hand deep data, statistics or maths to `analyst` (analytics plugin) when installed, and design work to `preflight` / `workflow`.
