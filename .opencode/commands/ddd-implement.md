---
description: "Gate 3: Generate implementation tasks from UI architecture"
agent: architect
subtask: true
---

# Gate 3: Implementation Planning

## STRICT PRECONDITION CHECK

**BEFORE DOING ANYTHING ELSE:**

1. Check if `design/02-orca.md` exists
2. Read its contents

**IF THE FILE DOES NOT EXIST OR IS EMPTY:**
Respond ONLY with this message and STOP:
```
❌ Gate 3 Blocked

`design/02-orca.md` not found or empty.

You must complete UI architecture first.
Run `/ddd-orca` to proceed.
```

---

## If Preconditions Pass

1. Read both `design/01-domain.md` and `design/02-orca.md`
2. Generate a prioritized implementation checklist
3. Group tasks by component/feature
4. Include file paths where code should live
5. Write to `design/03-tasks.md`
6. STOP and present summary

## Task Checklist Format

Write `design/03-tasks.md` with this structure:

```markdown
# Implementation Tasks

Generated from: `design/01-domain.md`, `design/02-orca.md`

## Phase 1: Domain Layer

- [ ] Create `src/domain/[Aggregate]/types.ts` - Type definitions
- [ ] Create `src/domain/[Aggregate]/[Aggregate].ts` - Aggregate logic
- [ ] Create `src/domain/[Aggregate]/events.ts` - Domain events

## Phase 2: Application Layer

- [ ] Create `src/hooks/use[Command].ts` - Command handlers
- [ ] Create `src/hooks/use[Query].ts` - Query hooks

## Phase 3: UI Components

- [ ] Create `src/components/[Object]/[Object]Card.tsx`
- [ ] Create `src/components/[Object]/[Object]Detail.tsx`
- [ ] Create `src/components/[Object]/[Object]Form.tsx`

## Phase 4: Screens

- [ ] Create `src/screens/[Screen].tsx`

## Phase 5: Integration

- [ ] Wire up routing
- [ ] Connect state management
- [ ] Add error handling
```

## After Writing

Respond with:

```
✅ Implementation plan created: `design/03-tasks.md`

## Summary
- Domain types: [N] files
- Hooks: [N] files
- Components: [N] files
- Screens: [N] files

## Ready for Implementation

The design phase is complete. You can now:
1. Switch to the Build agent (Tab key)
2. Ask it to implement tasks from `design/03-tasks.md`
3. Or implement manually following the checklist

The Build agent should reference `design/02-orca.md` for component specifications.
```
