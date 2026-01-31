# opencode-architect

A design-first workflow for [OpenCode](https://github.com/sst/opencode) that transforms vague requirements into well-architected UI code through Domain-Driven Design and ORCA methodology.

## The Problem

AI coding assistants produce CRUD interfaces that expose database schemas, not user intent.

When a user changes a product price from $85 to $80, a CRUD UI sees "price changed." But what was the *intent*? A promotional discount? A typo correction? A competitive adjustment? Each requires different system behavior, but the generic "Edit → Save" pattern loses this information forever.

Beyond intent loss, AI agents suffer from:

- **Skipped steps**: Without guardrails, agents jump straight to code, producing generic data-entry forms
- **Context loss**: By the time implementation begins, business rules established earlier in the conversation are forgotten
- **No feedback loops**: Users can't validate the AI's understanding until code is written, when changes are expensive

## The Solution

A 3-gate workflow that enforces design-first thinking with explicit user approval at each stage.

```
┌─────────────┐      ┌─────────────┐      ┌─────────────┐
│  /ddd-start │      │  /ddd-orca  │      │/ddd-implement│
│             │      │             │      │             │
│   Gate 1    │ ───▶ │   Gate 2    │ ───▶ │   Gate 3    │
│   Domain    │      │     UI      │      │   Tasks     │
│  Discovery  │      │ Architecture│      │  Planning   │
└──────┬──────┘      └──────┬──────┘      └──────┬──────┘
       │                    │                    │
       ▼                    ▼                    ▼
design/01-domain.md   design/02-orca.md   design/03-tasks.md
```

Each gate:
- Requires the previous artifact to exist (enforced via precondition checks)
- Produces a persistent design document (survives context loss)
- Stops and requests user review before proceeding

The result: task-based UIs that capture business intent, with full traceability from requirements to implementation.

## Quick Start

```bash
# Clone the repository
git clone <repo-url> opencode-architect
cd opencode-architect

# Copy configuration to your project
cp -r .opencode /path/to/your/project/
cp opencode.json /path/to/your/project/
cp AGENTS.md /path/to/your/project/
mkdir -p /path/to/your/project/design

# Or use it directly in this repo
opencode
```

Then run the workflow:

```
/ddd-start A habit tracking app where users can create habits and mark them complete daily
```

## How It Works

### Gate 1: Domain Discovery (`/ddd-start`)

The `@architect` agent (Claude Opus via GitHub Copilot) facilitates domain modeling through guided discovery.

**What it does:**
- Asks clarifying questions about the business domain
- Challenges vague requirements ("What happens when a habit is skipped?")
- Extracts Ubiquitous Language, Bounded Contexts, Aggregates, Invariants
- Maps Commands and Events
- Writes findings to `design/01-domain.md`

**The agent acts as a facilitator**, not a solution generator. It will push back on ambiguity and probe for edge cases before producing the domain model.

### Gate 2: UI Architecture (`/ddd-orca`)

Transforms the domain model into UI architecture using ORCA methodology.

**Prerequisite:** `design/01-domain.md` must exist. If missing, the command stops with an error.

**What it does:**
- Maps Aggregates → UI Objects (pages, cards, modals)
- Maps Commands → CTAs (buttons, forms, actions)
- Defines Relationships → Navigation patterns
- Creates State Capability matrices (which actions are available in which states)
- Generates Screen Inventory
- Writes findings to `design/02-orca.md`

### Gate 3: Implementation Planning (`/ddd-implement`)

Generates a phased implementation checklist for the build agent.

**Prerequisite:** `design/02-orca.md` must exist.

**What it does:**
- Reads both domain and ORCA artifacts
- Generates task checklist organized by phase (Domain → Hooks → Components → Screens)
- Includes specific file paths
- Writes to `design/03-tasks.md`
- Hands off to the build agent for implementation

## Example: Habit Tracker

Running `/ddd-start A habit tracking app` produces artifacts like:

### `design/01-domain.md` (excerpt)

```markdown
## Ubiquitous Language

| Term | Definition | Context |
|------|------------|---------|
| Habit | A recurring behavior the user wants to track | Habits |
| Completion | A record that a habit was done on a specific date | Habits |
| Streak | Consecutive days a habit was completed | Habits |

## Bounded Context: Habits

### Aggregate: Habit

**Root Entity:** Habit
**Entities:** None
**Value Objects:** Frequency (daily, weekly, custom)

**Invariants:**
1. Habit name must not be empty
2. Habit must have a valid frequency
3. Archived habits cannot be completed

**Commands:**
| Command | Description | Emits Event |
|---------|-------------|-------------|
| CreateHabit | Create a new habit | HabitCreated |
| ArchiveHabit | Soft-delete a habit | HabitArchived |

**Events:**
| Event | Description |
|-------|-------------|
| HabitCreated | A new habit was created |
| HabitCompleted | A habit was marked complete for a date |
...
```

### `design/02-orca.md` (excerpt)

```markdown
## Objects

### Habit

**Source Aggregate:** Habit
**Primary Identifier:** name

**Representations:**
- List View: Card with checkbox
- Detail View: Full page with history

#### Attributes

| Attribute | Type | Priority | Format |
|-----------|------|----------|--------|
| name | string | P1 | Plain text |
| streak | number | P1 | "X days" |
| completedToday | boolean | P1 | Checkbox |
| frequency | enum | P2 | Badge |

#### CTAs

##### Complete Habit
- **Command:** MarkComplete
- **Control:** Checkbox toggle
- **Enabled When:** Habit is not archived, not already completed today

##### Archive Habit
- **Control:** Menu item with confirmation
- **Enabled When:** Habit is not archived

#### State Capabilities

| State | Visual | Available CTAs |
|-------|--------|----------------|
| Active | None | Complete, Edit, Archive |
| Completed Today | Checkmark | Undo, Edit, Archive |
| Archived | Gray, strikethrough | Restore |

## Screen Inventory

| Screen | Primary Object | Purpose | Key CTAs |
|--------|---------------|---------|----------|
| Today | Habit (list) | Daily check-in | Complete habits |
| Habit Detail | Habit | History, settings | Edit, Archive |
| Create Habit | Habit (form) | Add new habit | Save, Cancel |
...
```

### `design/03-tasks.md` (excerpt)

```markdown
## Phase 1: Domain Layer

- [ ] Create `src/domain/habit/types.ts` - Habit, Frequency types
- [ ] Create `src/domain/habit/habit.ts` - Habit aggregate logic
- [ ] Create `src/domain/habit/events.ts` - HabitCreated, HabitCompleted events

## Phase 2: Application Layer

- [ ] Create `src/hooks/useCreateHabit.ts`
- [ ] Create `src/hooks/useCompleteHabit.ts`
- [ ] Create `src/hooks/useHabits.ts` - Query hook

## Phase 3: UI Components

- [ ] Create `src/components/habit/HabitCard.tsx`
- [ ] Create `src/components/habit/HabitCheckbox.tsx`
- [ ] Create `src/components/habit/HabitForm.tsx`

## Phase 4: Screens

- [ ] Create `src/screens/TodayScreen.tsx`
- [ ] Create `src/screens/HabitDetailScreen.tsx`
...
```

## File Structure

```
your-project/
├── .opencode/
│   ├── agents/
│   │   └── architect.md         # @architect subagent (github-copilot/claude-opus-4.5)
│   ├── skills/
│   │   ├── define-domain/
│   │   │   └── SKILL.md         # DDD extraction methodology
│   │   └── map-orca/
│   │       └── SKILL.md         # OOUX transformation rules
│   └── commands/
│       ├── ddd-start.md         # Gate 1: Domain Discovery
│       ├── ddd-orca.md          # Gate 2: UI Architecture
│       └── ddd-implement.md     # Gate 3: Implementation Planning
├── docs/
│   ├── methodology/             # Loaded as agent context
│   │   ├── ddd-overview.md
│   │   ├── orca-overview.md
│   │   └── task-based-ui.md
│   ├── workflow/
│   │   └── gate-rules.md
│   └── TROUBLESHOOTING.md
├── design/                      # Generated artifacts
│   ├── 01-domain.md
│   ├── 02-orca.md
│   └── 03-tasks.md
├── src/                         # Implementation (after Gate 3)
├── AGENTS.md                    # Project rules
├── opencode.json                # Configuration + instructions
└── LICENSE
```

## Customization

### Change the Model

Edit `.opencode/agents/architect.md`:

```yaml
---
# GitHub Copilot (default):
model: github-copilot/claude-opus-4.5

# Or use Anthropic direct:
# model: anthropic/claude-opus-4-20250514

# Or use a lighter model:
# model: github-copilot/claude-sonnet-4.5

temperature: 0.3  # Adjust creativity
---
```

Run `opencode models` to see all available models for your configured providers.

### Add Domain-Specific Examples

Enhance skills with your domain knowledge. Edit `.opencode/skills/define-domain/SKILL.md` to add:

```markdown
## Domain-Specific Patterns

### E-Commerce
- Order aggregate typically contains LineItems
- Inventory is often a separate bounded context
- Payment and Fulfillment are downstream contexts

### SaaS
- Tenant/Organization is usually root aggregate
- Subscription lifecycle is a key process
- Usage metering may be a separate context
```

### Add Custom Gates

Create new commands that check for specific artifacts:

```markdown
---
description: "Gate 4: Generate API contracts"
agent: architect
subtask: true
---

## STRICT PRECONDITION CHECK

1. Read `design/03-tasks.md`
2. If not found, respond: "Run `/ddd-implement` first" and STOP

## If Preconditions Pass

Generate OpenAPI spec based on Commands and Queries...
```

### Adjust Permissions

Edit `opencode.json`:

```json
{
  "permission": {
    "edit": "allow",  // Don't prompt for file edits
    "bash": {
      "*": "deny",    // Disable all bash commands
      "git *": "allow"
    }
  }
}
```

## Methodology

This workflow combines three established methodologies:

### Domain-Driven Design (Eric Evans)

Strategic patterns for modeling complex business domains:
- Ubiquitous Language ensures shared vocabulary
- Bounded Contexts define model boundaries
- Aggregates enforce consistency rules

### Task-Based UI (Greg Young, CQRS)

UI patterns that capture user intent:
- Commands represent explicit actions, not generic CRUD
- Each action has specific meaning and side effects
- State determines available actions

### OOUX/ORCA (Sophia Prater)

Object-oriented UX design:
- Objects derived from domain aggregates
- Relationships define navigation
- CTAs map directly from commands
- Attributes shape view models

## Troubleshooting

See [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) for common issues:
- Skill not loading
- Command not found
- Gate blocked unexpectedly
- Agent writes code instead of design

## License

MIT License. See [LICENSE](LICENSE).
