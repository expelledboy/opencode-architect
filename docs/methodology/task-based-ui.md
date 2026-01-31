# Task-Based UI Principles

This document explains why we use task-based UI instead of CRUD. Reference these principles to avoid generating generic data-entry interfaces.

## The Problem with CRUD

CRUD (Create, Read, Update, Delete) interfaces expose database operations directly to users. This loses business intent.

**The Price Change Problem:**

A user changes a product price from $85 to $80.

With CRUD UI:
```
[Edit Product] → [Change Price Field] → [Save]
```

The system sees: "Price changed from 85 to 80"

But what was the *intent*?
- **Price Decrease**: A sale! Notify users who wishlisted this product.
- **Price Correction**: Fix a typo. No notification needed.
- **Competitive Adjustment**: Match a competitor. Log for analytics.

CRUD UI cannot distinguish these. The intent is lost forever.

## The Task-Based Alternative

Task-Based UI makes actions explicit. Each action is a named Command that captures intent.

```
[Decrease Price] → "Notify wishlist users?" → [Confirm]
[Correct Price] → [Confirm]
[Match Competitor] → "Which competitor?" → [Confirm]
```

Now the system knows exactly what happened and can respond appropriately.

## Identifying Task Boundaries

Group properties by what changes together and why:

**Example: Product Entity**

| Property Group | Context | UI Approach |
|----------------|---------|-------------|
| Name, Description, Images | Catalog | CRUD-ish (Edit Product) |
| Price, Sale Status, Free Shipping | Sales | Task-based (Adjust Pricing) |
| Cost, Supplier | Purchasing | Separate workflow |
| Quantity, Location | Warehouse | Task-based (Inventory Adjustment) |

Each group may have different:
- Authorization rules (who can change it)
- Audit requirements (what to log)
- Side effects (what else happens)

## Commands Capture Intent

Commands are the verbs of your system. They should be:

**Imperative tense:** `PlaceOrder`, `CancelSubscription`, `ArchiveProject`

**Specific:** Not "UpdateUser" but "ChangeEmail", "UpdatePassword", "DeactivateAccount"

**Minimal payload:** Only the data needed for this action, not the entire entity

**Bad:**
```json
POST /api/users/123
{ "name": "John", "email": "new@email.com", "role": "admin", ... }
```

**Good:**
```json
POST /api/users/123/change-email
{ "newEmail": "new@email.com" }
```

## The Inductive UI Principle

From Microsoft Research (2001):

> "Users don't construct an adequate mental model of the product... Even many long-time users never master common procedures."

The solution: **Guide users through processes with contextual actions.**

Instead of presenting all possible actions, show:
- What the user can do *right now*
- What the *next step* is
- Why certain actions are *unavailable*

## Applying to AI-Generated UIs

When generating UI from a domain model:

**Don't:**
- Create generic "Edit [Entity]" forms with all fields
- Use the same form for create and update
- Show all actions regardless of state

**Do:**
- Map each Command to a specific UI action
- Show only fields required for that command
- Enable/disable actions based on entity state
- Use action names that match the Ubiquitous Language

## State-Dependent Actions

Not all commands are always available. Consider:

**Order States:**
| State | Available Commands | Unavailable |
|-------|-------------------|-------------|
| Draft | Submit, Edit, Delete | Ship, Refund |
| Submitted | Cancel | Edit, Delete, Ship |
| Paid | Ship, Refund | Edit, Cancel |
| Shipped | Track, Refund | Everything else |

The UI should reflect this. Use:
- **Disabled buttons** with tooltips explaining why
- **Hidden actions** for states where they'll never apply
- **Confirmation dialogs** for destructive or irreversible actions

## View Models vs Edit Models

Separate what you display from what you edit:

**View Model (Read Side):**
- Optimized for display
- May aggregate data from multiple sources
- Includes computed fields ("3 days ago", "87% complete")
- Shaped for specific screens

**Command Payload (Write Side):**
- Minimal data for the action
- Only what's needed to validate and execute
- No computed fields

This separation (CQRS) keeps UIs fast and commands focused.

## Checklist: Is This Task-Based?

When reviewing generated UI:

- [ ] Does each button/action map to a specific Command?
- [ ] Are action names verbs from the Ubiquitous Language?
- [ ] Do forms request only data needed for that action?
- [ ] Are actions contextually enabled/disabled based on state?
- [ ] Can we tell the user's *intent* from the action they took?
- [ ] Are different intents captured as different commands?
