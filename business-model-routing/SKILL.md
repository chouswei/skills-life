---
name: business-model-routing
description: >-
  Use first when a business-model ask arrives and the step is unclear — routes
  to story, parts, revenue type, numbers, next test, or a Jobs-style decision
  on a product, plan or design.
metadata:
  pattern: pipeline
  version: "1.0.0"
---
# Business model routing

Use when a business-model ask arrives and the step is unclear. Prefer one primary skill.

## Chain

The business-model checks run in this order: story -> parts -> revenue -> numbers -> test. A failed earlier step stops the later ones; each skill's own stop rule decides.

## Route

| Ask | Skill |
|-----|--------|
| Decide whether a business story holds: audience, problem, offering, needs, and required partners (chain step 1) | [business-model-story](../business-model-story/SKILL.md) |
| Check that a business model states value, offering, customers, revenue, costs, and profit, without filling blanks (chain step 2) | [business-model-parts](../business-model-parts/SKILL.md) |
| Choose one primary revenue type from the closed list, and name the types it rules out (chain step 3) | [business-model-revenue](../business-model-revenue/SKILL.md) |
| Judge whether stated prices, costs, gross profit, and cash flow add up, without inventing missing figures (chain step 4) | [business-model-numbers](../business-model-numbers/SKILL.md) |
| Choose the next check that could kill a business story or its numbers, and what result would force a redo (chain step 5) | [business-model-test](../business-model-test/SKILL.md) |
| Judge a product, plan, or design by one direction, coherence of the whole experience, experience before technology, and hard limits (separate from the chain; not part of the chain) | [jobs-decision](../jobs-decision/SKILL.md) |

## Defaults

- Language: follow the user's language.
- Never invent facts, figures or sources — mark unknowns.
