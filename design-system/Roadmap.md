# Roadmap

How the Finora design system grows, in five phases.

## Phase 1: Foundations (done)

Colour tokens (brand, text, surface, status), seven text styles, 4pt spacing scale, five radii, three shadows, line icon rules. Also set up as Figma variables and styles in the Finora file.

## Phase 2: Core components (done)

Button (primary, secondary, ghost), Status chip (danger, warning, success, info, neutral), List row, Input field, Top bar, Bottom nav (4 states), Toggle (on, off), plus Stat card and Banner. These cover the 8 high-fidelity screens.

## Phase 3: More components (next)

| Component | Why it is needed |
|---|---|
| Bottom sheet | Record payment, filters, share options |
| Amount input | Rupee keypad with Indian grouping as you type |
| Segmented control | 30 / 90 days on Cash flow |
| Filter pill | Invoice list filters with counts |
| Invoice line item | Products (qty x rate, HSN), services, retainers |
| Progress bar | Paid so far on an invoice |
| Bar chart | Money in vs money out by week |
| Empty state | First-time Home, no invoices yet |
| Toast | "Payment saved", "Reminder sent" |
| Dialog | Confirm delete, discard draft |
| Date picker | Due date, event or job date |
| Skeleton loader | Lists while loading |

## Phase 4: Patterns

Create invoice (one pattern, three business-type variants), record payment, follow up overdue, onboarding steps, error and offline states, WhatsApp message previews.

## Phase 5: Governance

- Naming: `category/name` in Figma, `category-name` in code.
- Every component gets a README with when to use, when not to, and states.
- Version the Figma library; changes are reviewed against the principles.
- Later: dark theme, Hindi and regional languages (check longer labels), tablet layout.
