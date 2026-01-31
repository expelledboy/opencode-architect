---
name: define-domain
description: "DDD methodology for extracting domain models from requirements. Guides identification of Bounded Contexts, Aggregates, Entities, Value Objects, Domain Events, Commands, and Invariants."
---

# Domain-Driven Design Extraction Methodology

Use this skill when analyzing business requirements to produce a domain model.

## Step 1: Identify the Ubiquitous Language

Before modeling, establish shared vocabulary:

1. List all nouns mentioned in requirements (potential Entities/Value Objects)
2. List all verbs/actions (potential Commands/Events)
3. Flag ambiguous terms ("Order" in Sales vs Fulfillment)
4. Create a glossary with precise definitions

**Output Format:**
```markdown
## Ubiquitous Language

| Term | Definition | Context |
|------|------------|---------|
| Order | A customer's request to purchase items | Sales |
| Shipment | Physical package being delivered | Fulfillment |
```

## Step 2: Discover Bounded Contexts

Group related concepts that share language:

1. Look for natural boundaries (departments, teams, processes)
2. Identify where the same word means different things
3. Draw context boundaries around cohesive concepts

**Questions to Ask:**
- "Who owns this data?"
- "When does the meaning of X change?"
- "What team would implement this?"

## Step 3: Define Aggregates

For each Bounded Context, identify Aggregates:

1. Find the "root" entity that controls a cluster of objects
2. Define the consistency boundary (what must be updated together)
3. Identify Invariants (rules that must always be true)

**Aggregate Template:**
```markdown
### Aggregate: [Name]

**Root Entity:** [Name]

**Entities:**
- [Entity]: [Description]

**Value Objects:**
- [VO]: [Description]

**Invariants (Business Rules):**
1. [Rule in plain English]
2. [Rule in plain English]

**Lifecycle States:**
- [State1] -> [State2] -> [State3]
```

## Step 4: Map Commands and Events

For each Aggregate:

1. **Commands:** Actions that change state (imperative: "PlaceOrder")
2. **Events:** Facts that happened (past tense: "OrderPlaced")
3. **Queries:** Read operations (no state change)

**Questions to Ask:**
- "What causes this to change?"
- "Who needs to know when this happens?"
- "What happens if this fails?"

## Step 5: Identify Policies

Policies are reactive rules:
- "When [Event] occurs, then [Command] should happen"
- Include conditions/guards
- Note any time delays

## Output Template: `design/01-domain.md`

Write the domain model using this structure:

```markdown
# Domain Model: [Project Name]

## Ubiquitous Language

| Term | Definition | Context |
|------|------------|---------|

## Bounded Contexts

### [Context Name]
**Purpose:** [One sentence]
**Owner:** [Team/Person]

#### Aggregates

##### [Aggregate Name]
**Root Entity:** [Name]

**Entities:**
- 

**Value Objects:**
- 

**Invariants:**
1. 

**Commands:**
| Command | Description | Emits Event |
|---------|-------------|-------------|

**Events:**
| Event | Description | Triggered By |
|-------|-------------|--------------|

**Lifecycle:**
[State diagram or list]

## Policies

| Policy | Trigger Event | Action | Condition |
|--------|---------------|--------|-----------|

## Context Map

| Upstream | Downstream | Relationship |
|----------|------------|--------------|
```
