---
name: map-orca
description: "OOUX/ORCA methodology for mapping domain models to UI architecture. Transforms Aggregates into Objects, Commands into CTAs, and derives View Models."
---

# ORCA: Object-Oriented UX Mapping

Use this skill to transform a domain model (`design/01-domain.md`) into UI architecture.

## The ORCA Framework

| Letter | Meaning | Maps From DDD | UI Result |
|--------|---------|---------------|-----------|
| O | Objects | Aggregate Root | Page / Container Component |
| R | Relationships | Entity References | Navigation Links |
| C | CTAs (Calls-to-Action) | Commands | Buttons / Forms |
| A | Attributes | Entity Fields + Value Objects | Display Fields |

## Step 1: Identify UI Objects

For each Aggregate in the domain model:

1. The Aggregate Root becomes a UI Object
2. Determine its primary representation (Card, Row, Detail Page)
3. Consider multiple views (List view vs Detail view)

**Object Template:**
```markdown
### Object: [Name]

**Source Aggregate:** [DDD Aggregate Name]

**Representations:**
- **List View:** [Card | Table Row | Tile]
- **Detail View:** [Full Page | Modal | Side Panel]

**Primary Identifier:** [Field shown to identify this object]
```

## Step 2: Define Relationships (Navigation)

For each relationship between Aggregates:

1. Determine navigation direction (one-way or bidirectional)
2. Choose interaction pattern (link, drill-down, modal)
3. Consider cardinality (1:1, 1:many, many:many)

**Relationship Types:**
| Type | UI Pattern | Example |
|------|------------|---------|
| Parent → Children | Drill-down list | Order → Line Items |
| Reference | Link | Order → Customer (link to profile) |
| Collection | Inline list/table | Customer → Orders (recent orders panel) |

## Step 3: Map CTAs (Commands → UI Actions)

For each Command in the domain:

1. Determine which Object "owns" this action
2. Choose the UI control (button, form, gesture)
3. Define required input fields
4. Specify state conditions (when is it enabled?)

**CTA Template:**
```markdown
#### CTA: [Action Name]

**Source Command:** [DDD Command]
**Belongs To:** [Object Name]
**UI Control:** [Button | Form | Menu Item | Swipe Action]

**Input Fields:**
| Field | Type | Required | Validation |
|-------|------|----------|------------|

**Preconditions (Enabled When):**
- Object state is [X]
- User role is [Y]

**Success Outcome:**
- [What happens in the UI]
- [Navigation, toast, refresh]
```

## Step 4: Define Attributes (View Model)

For each Object representation:

1. List visible attributes with display priority
2. Group attributes logically (header, body, metadata)
3. Specify formatting rules

**Attribute Priority:**
- **P1 (Always Visible):** Title, status, primary identifier
- **P2 (Summary):** Key info shown in list view
- **P3 (Detail Only):** Full info on detail page
- **P4 (On Demand):** Shown via expand/tooltip

## Step 5: State-Dependent UI

For Objects with lifecycle states:

1. Map which CTAs are available in each state
2. Define visual indicators for each state
3. Specify disabled vs hidden actions

**State Capability Matrix:**
```markdown
| State | Available CTAs | Visual Indicator |
|-------|----------------|------------------|
| Draft | Edit, Delete, Submit | Gray badge |
| Pending | Cancel | Yellow badge |
| Active | Complete, Pause | Green badge |
```

## Output Template: `design/02-orca.md`

Write the UI architecture using this structure:

```markdown
# UI Architecture: [Project Name]

## Objects

### [Object Name]

**Source:** [Aggregate Name]
**Representations:** List (Card), Detail (Page)

#### Attributes

| Attribute | Type | Priority | Format | Source |
|-----------|------|----------|--------|--------|

#### Relationships

| Related Object | Cardinality | UI Pattern | Navigation |
|----------------|-------------|------------|------------|

#### CTAs

##### [CTA Name]
- **Command:** [Source Command]
- **Control:** [Button/Form/etc]
- **Inputs:** [Field list]
- **Enabled When:** [Conditions]

#### State Capabilities

| State | Visual | Available CTAs |
|-------|--------|----------------|

---

## Screen Inventory

| Screen | Primary Object | Purpose | Key CTAs |
|--------|---------------|---------|----------|

## Component Hierarchy

App
├── [Object]ListView
│   └── [Object]Card
│       ├── [Object]StatusBadge
│       └── [Object]QuickActions
└── [Object]DetailView
    ├── [Object]Header
    ├── [Object]AttributePanel
    └── [Object]CTABar
```
