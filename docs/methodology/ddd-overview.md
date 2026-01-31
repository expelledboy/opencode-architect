# Domain-Driven Design Overview

This document provides DDD context for the architect agent. Reference these concepts when extracting domain models from requirements.

## Core Concepts

### Ubiquitous Language

A shared vocabulary between developers and domain experts. Every term has one precise meaning within a Bounded Context.

**Why it matters:** Ambiguous terms cause bugs. "Order" in Sales means something different than "Order" in Fulfillment.

**Action:** Always establish a glossary before modeling. Flag terms that seem to mean the same thing.

### Bounded Contexts

A boundary within which a domain model applies. Different contexts may use the same words with different meanings.

**Identifying boundaries:**
- Where does the meaning of a term change?
- Who owns this data?
- What team would implement this?

### Aggregates

A cluster of domain objects treated as a single unit for data changes. The Aggregate Root is the entry point.

**Key properties:**
- Consistency boundary: all changes within an aggregate are atomic
- External references: only reference aggregates by their root's ID
- Invariants: business rules that must always be true within the aggregate

### Entities vs Value Objects

| Concept | Identity | Mutability | Example |
|---------|----------|------------|---------|
| Entity | Has unique ID | Can change over time | User, Order |
| Value Object | Defined by attributes | Immutable | Money, Address, DateRange |

### Commands and Events

| Type | Tense | Purpose | Example |
|------|-------|---------|---------|
| Command | Imperative | Request to change state | `PlaceOrder`, `CancelSubscription` |
| Event | Past tense | Fact that happened | `OrderPlaced`, `SubscriptionCancelled` |

**Rule:** Commands can fail (validation, business rules). Events are immutable facts.

### Policies

Reactive rules that respond to events:

```
When [Event] occurs
If [Condition]
Then dispatch [Command]
```

Example: "When OrderPlaced, if PaymentMethod is CreditCard, then dispatch AuthorizePayment"

## Invariants (Business Rules)

Invariants are rules that must ALWAYS be true within an aggregate. They are the core of your domain logic.

**Examples:**
- "An Order must have at least one line item"
- "Total must equal sum of line items"
- "Cannot ship an order that hasn't been paid"

**How to discover them:**
- Ask: "What would make this invalid?"
- Ask: "What can never happen?"
- Look for words like "must", "cannot", "always", "never"

## Entity Identification (FQID Pattern)

Use Fully Qualified IDs to reference domain entities unambiguously:

```
<kind>.<context>.<Name>[@<version>]
```

**Kinds:**
| Kind | Description |
|------|-------------|
| `ctx` | Bounded Context |
| `actor` | User or system that initiates actions |
| `command` | Request to change state |
| `aggregate` | Consistency boundary |
| `event` | Fact that happened |
| `policy` | Reactive rule |
| `readModel` | Optimized read projection |

**Examples:**
- `aggregate.checkout.Order`
- `command.checkout.PlaceOrder@v1`
- `event.payments.PaymentAuthorized@v1`
- `policy.fulfillment.ShipWhenPaid`

## Context Map Patterns

When bounded contexts integrate:

| Pattern | Description |
|---------|-------------|
| `PARTNER` | Two teams cooperate closely |
| `CUST_SUP` | Customer-Supplier (downstream depends on upstream) |
| `CONFORMIST` | Downstream conforms to upstream model |
| `ACL` | Anti-Corruption Layer (translation between models) |
| `OHS` | Open Host Service (published API) |

## Validation Checklist

When reviewing a domain model, verify:

- [ ] Every command has exactly one handler (aggregate)
- [ ] Every event has at least one consumer
- [ ] All entity references resolve to existing entities
- [ ] Invariants are explicit and testable
- [ ] Ubiquitous language is consistent throughout
