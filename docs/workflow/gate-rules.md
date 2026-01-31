# Gate Rules and Workflow Enforcement

This document defines the strict workflow rules for the DDD-to-UI pipeline. These rules ensure design artifacts are created and approved before implementation begins.

## The 3-Gate Workflow

```
┌─────────────┐      ┌─────────────┐      ┌─────────────┐
│   Gate 1    │      │   Gate 2    │      │   Gate 3    │
│   Domain    │ ───▶ │     UI      │ ───▶ │   Tasks     │
│  Discovery  │      │ Architecture│      │  Planning   │
└──────┬──────┘      └──────┬──────┘      └──────┬──────┘
       │                    │                    │
       ▼                    ▼                    ▼
design/01-domain.md   design/02-orca.md   design/03-tasks.md
```

## Gate Definitions

### Gate 1: Domain Discovery

**Command:** `/ddd-start`
**Prerequisite:** None
**Output:** `design/01-domain.md`
**Skills:** `define-domain`

**Purpose:** Extract a domain model from requirements through facilitated discovery.

**Process:**
1. Ask clarifying questions about the business domain
2. Establish Ubiquitous Language (glossary)
3. Identify Bounded Contexts
4. Define Aggregates with Invariants
5. Map Commands and Events
6. Identify Policies
7. Write to `design/01-domain.md`
8. STOP and request user review

### Gate 2: UI Architecture

**Command:** `/ddd-orca`
**Prerequisite:** `design/01-domain.md` must exist and be complete
**Output:** `design/02-orca.md`
**Skills:** `map-orca`

**Purpose:** Transform the domain model into UI architecture using ORCA methodology.

**Process:**
1. Read and validate `design/01-domain.md`
2. Transform Aggregates → UI Objects
3. Define Relationships → Navigation patterns
4. Map Commands → CTAs
5. Identify Attributes → View models
6. Create State Capability matrices
7. Generate Screen Inventory
8. Write to `design/02-orca.md`
9. STOP and request user review

### Gate 3: Implementation Planning

**Command:** `/ddd-implement`
**Prerequisite:** `design/02-orca.md` must exist and be complete
**Output:** `design/03-tasks.md`
**Skills:** None (uses both design artifacts)

**Purpose:** Generate a phased implementation checklist for the build agent.

**Process:**
1. Read both `design/01-domain.md` and `design/02-orca.md`
2. Generate task checklist organized by phase
3. Include specific file paths
4. Write to `design/03-tasks.md`
5. STOP and hand off to build agent

## Strict Enforcement Rules

### Rule 1: File-Based Preconditions

Each gate MUST check for required files before proceeding:

```
BEFORE ANY OTHER ACTION:
1. Attempt to read the prerequisite file
2. If file does not exist → STOP with error message
3. If file is empty or template-only → STOP with error message
4. Only proceed if file contains valid content
```

### Rule 2: Explicit Stop Points

After writing an artifact, the agent MUST:
- Stop processing
- Summarize what was written
- Ask user to review the artifact
- Provide the next command to run

The agent must NOT automatically proceed to the next gate.

### Rule 3: No Code Before Design

The architect agent is FORBIDDEN from:
- Writing to `src/` directory
- Generating implementation code
- Creating component files

Implementation only happens AFTER:
1. User approves `design/02-orca.md`
2. User runs `/ddd-implement`
3. User switches to build agent

### Rule 4: Facilitator Behavior

During Gate 1, the agent must act as a facilitator:
- Ask questions before assuming
- Challenge vague requirements
- Probe for edge cases
- Verify terminology
- Never skip to solutions

## Error Messages

When a gate is blocked, use these exact messages:

**Gate 2 Blocked (missing domain):**
```
Gate 2 Blocked

`design/01-domain.md` not found or empty.

You must complete domain discovery first.
Run `/ddd-start` to begin.
```

**Gate 2 Blocked (incomplete domain):**
```
Gate 2 Blocked

`design/01-domain.md` appears incomplete. Missing:
- [list specific missing sections]

Continue domain discovery with `/ddd-start` or manually edit the file.
```

**Gate 3 Blocked (missing ORCA):**
```
Gate 3 Blocked

`design/02-orca.md` not found or empty.

You must complete UI architecture first.
Run `/ddd-orca` to proceed.
```

## Why This Strictness?

### Problem: Context Loss

In long conversations, agents "forget" earlier decisions. By the time code is written, business rules established in the first 10 messages may be lost.

**Solution:** Persist decisions in files. The agent re-reads these files at each gate, ensuring continuity.

### Problem: Skipped Steps

Without guardrails, agents jump straight to code, producing generic CRUD interfaces.

**Solution:** Explicit precondition checks that block progress until artifacts exist.

### Problem: No Feedback Loops

Users can't validate AI's understanding until code is written, when it's expensive to change.

**Solution:** Mandatory stop points after each artifact, requiring user review before proceeding.

## File Completeness Criteria

### `design/01-domain.md` is complete when it contains:
- [ ] Ubiquitous Language table (at least 3 terms)
- [ ] At least one Bounded Context
- [ ] At least one Aggregate with:
  - Root entity identified
  - At least one Invariant
  - At least one Command
  - At least one Event

### `design/02-orca.md` is complete when it contains:
- [ ] At least one UI Object with representations defined
- [ ] At least one CTA mapped from a Command
- [ ] Attributes listed for each Object
- [ ] Screen Inventory with at least 2 screens
