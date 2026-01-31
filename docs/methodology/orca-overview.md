# ORCA: Object-Oriented UX Methodology

This document provides ORCA context for the architect agent. Use this methodology to transform domain models into UI architecture.

## The ORCA Framework

ORCA is a systematic approach to UI design that ensures every interface element traces back to domain concepts.

| Letter | Meaning | Source (DDD) | UI Result |
|--------|---------|--------------|-----------|
| **O** | Objects | Aggregate Root | Page, Container, Card |
| **R** | Relationships | Entity References | Navigation, Links |
| **C** | CTAs (Calls-to-Action) | Commands | Buttons, Forms |
| **A** | Attributes | Fields, Value Objects | Display elements |

## Objects: From Aggregates to UI

Every Aggregate Root becomes a UI Object. Consider multiple representations:

**Representation types:**
| Type | Use Case | Example |
|------|----------|---------|
| Card | List/grid views | Product card in catalog |
| Row | Table/list views | Order row in dashboard |
| Detail Page | Full information | Product detail page |
| Modal | Quick actions | Edit profile modal |
| Inline | Embedded context | Line item in order |

**Object definition template:**
```markdown
### Object: [Name]

**Source Aggregate:** [DDD Aggregate]
**Primary Identifier:** [Field that identifies this to users]

**Representations:**
- List View: [Card | Row | Tile]
- Detail View: [Page | Modal | Panel]
```

## Relationships: Navigation Design

Relationships between aggregates determine how users navigate.

**Relationship patterns:**

| Type | UI Pattern | Example |
|------|------------|---------|
| Parent → Children | Drill-down list | Order → Line Items |
| Reference | Clickable link | Order → Customer profile |
| Collection | Embedded list/table | Customer → Recent Orders |
| Peer | Tab or toggle | Product → Reviews |

**Questions to resolve:**
- Is navigation one-way or bidirectional?
- Should related items appear inline or require navigation?
- What's the cardinality? (1:1, 1:many, many:many)

## CTAs: Commands Become Actions

Every Command in the domain model maps to a CTA in the UI.

**CTA ownership rule:** Each CTA must be "owned" by exactly one Object. Ask: "Where does the user discover this action?"

**CTA types:**
| Control | Use When |
|---------|----------|
| Primary Button | Main happy-path action |
| Secondary Button | Alternative actions |
| Icon Button | Frequent, recognizable actions |
| Menu Item | Less common actions |
| Form | Action requires multiple inputs |
| Toggle/Checkbox | Binary state changes |
| Swipe/Gesture | Mobile quick actions |

**CTA definition template:**
```markdown
#### CTA: [Action Name]

**Source Command:** [DDD Command]
**Belongs To:** [Object]
**Control Type:** [Button | Form | Menu | etc.]

**Inputs:**
| Field | Type | Required | Validation |
|-------|------|----------|------------|

**Enabled When:** [Preconditions]
**Success Behavior:** [What happens after]
```

## Attributes: View Model Design

Attributes are the data displayed for each Object. Prioritize by visibility:

| Priority | Visibility | Examples |
|----------|------------|----------|
| P1 | Always visible | Title, status, primary ID |
| P2 | Summary/list view | Key metrics, dates |
| P3 | Detail view only | Full description, history |
| P4 | On-demand | Expand, tooltip, modal |

**Attribute considerations:**
- Formatting: dates, currency, truncation
- Computed vs stored: "3 days ago" vs timestamp
- Conditional display: show/hide based on state

## State-Dependent UI

Objects with lifecycle states need capability matrices.

**State Capability Matrix:**
```markdown
| State | Visual Indicator | Available CTAs | Hidden CTAs |
|-------|------------------|----------------|-------------|
| Draft | Gray badge | Edit, Delete, Submit | - |
| Pending | Yellow badge | Cancel | Edit |
| Active | Green badge | Complete, Pause | Delete |
| Completed | Checkmark | Archive | Edit, Delete |
```

**Rules:**
- Disabled CTAs: User can see but not use (explains why)
- Hidden CTAs: Removed entirely (reduces clutter)
- Visual indicators: Color, icon, badge, or label

## Screen Inventory

After defining Objects, compile a screen inventory:

```markdown
| Screen | Primary Object | Purpose | Key CTAs |
|--------|---------------|---------|----------|
| Dashboard | - | Overview, navigation | - |
| [Object] List | [Object] | Browse, filter, search | Create |
| [Object] Detail | [Object] | View, edit, actions | Edit, Delete, [domain CTAs] |
| [Object] Form | [Object] | Create or edit | Save, Cancel |
```

## Component Hierarchy

Derive component structure from Objects:

```
App
├── Navigation
├── [Object]ListView
│   ├── FilterBar
│   ├── [Object]Card (repeating)
│   │   ├── [Object]StatusBadge
│   │   └── [Object]QuickActions
│   └── Pagination
└── [Object]DetailView
    ├── [Object]Header
    ├── [Object]AttributePanel
    ├── [Related]List (inline relationship)
    └── [Object]CTABar
```

## ORCA Validation Checklist

- [ ] Every Aggregate has at least one UI Object
- [ ] Every Command has exactly one CTA
- [ ] Every CTA is owned by one Object
- [ ] Relationships have defined navigation patterns
- [ ] State-dependent Objects have capability matrices
- [ ] Screen inventory covers all user journeys
