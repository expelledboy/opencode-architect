---
description: "Gate 2: Map domain model to UI architecture using ORCA methodology"
agent: architect
subtask: true
---

# Gate 2: UI Architecture (ORCA Mapping)

## STRICT PRECONDITION CHECK

**BEFORE DOING ANYTHING ELSE:**

1. Check if `design/01-domain.md` exists
2. Read its contents

**IF THE FILE DOES NOT EXIST OR IS EMPTY:**
Respond ONLY with this message and STOP:
```
❌ Gate 2 Blocked

`design/01-domain.md` not found or empty.

You must complete domain discovery first.
Run `/ddd-start` to begin.
```

**IF THE FILE EXISTS BUT LOOKS INCOMPLETE** (missing Aggregates, no Invariants):
Respond ONLY with this message and STOP:
```
❌ Gate 2 Blocked

`design/01-domain.md` appears incomplete. Missing:
- [list what's missing]

Continue domain discovery with `/ddd-start` or manually edit the file.
```

---

## If Preconditions Pass

1. Load the `map-orca` skill
2. Read `design/01-domain.md` thoroughly
3. For each Aggregate, create a UI Object
4. Map Commands → CTAs
5. Define Attributes and Relationships
6. Create State Capability matrices
7. Generate Screen Inventory
8. Write to `design/02-orca.md`
9. STOP and present summary

## After Writing

When you finish `design/02-orca.md`, respond with:

```
✅ UI Architecture created: `design/02-orca.md`

## Summary
[2-3 sentence summary of UI structure]

## Key Screens
- [Screen 1]: [purpose]
- [Screen 2]: [purpose]

## Component Count
- Objects: [N]
- CTAs: [N]
- Screens: [N]

## Next Step
Please review `design/02-orca.md`. When satisfied, run `/ddd-implement` to generate implementation tasks.
```
