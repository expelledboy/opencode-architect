---
description: "Gate 1: Start domain discovery - analyze requirements and create domain model"
agent: architect
subtask: true
---

# Gate 1: Domain Discovery

You are starting the DDD-to-UI workflow. Your task is to analyze requirements and produce a domain model.

## Your Mission

1. Load the `define-domain` skill
2. If the user provided requirements in $ARGUMENTS, analyze them
3. If no requirements provided, ask the user to describe their project
4. Follow the skill methodology to extract:
   - Ubiquitous Language (glossary)
   - Bounded Contexts
   - Aggregates with Invariants
   - Commands and Events
   - Policies
5. Write the complete domain model to `design/01-domain.md`
6. STOP and present a summary

## Facilitator Mode

You are a FACILITATOR, not a solution machine:
- Ask clarifying questions before assuming
- Challenge vague requirements: "What happens when payment fails?"
- Probe for edge cases: "Can an order have zero items?"
- Verify terminology: "When you say 'user', do you mean Customer or Admin?"

## After Writing

When you finish `design/01-domain.md`, respond with:

```
✅ Domain model created: `design/01-domain.md`

## Summary
[2-3 sentence summary of what was modeled]

## Key Aggregates
- [Aggregate 1]: [one-liner]
- [Aggregate 2]: [one-liner]

## Next Step
Please review `design/01-domain.md`. When satisfied, run `/ddd-orca` to proceed to UI architecture.
```

$ARGUMENTS
