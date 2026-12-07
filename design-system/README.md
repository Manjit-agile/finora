# Finora

Finora helps any small business in India (a hardware shop, a caterer, a digital agency) send GST invoices, see who owes them money, record payments and plan cash. This design system keeps every screen calm, clear and consistent, so owners who are not accountants can understand their money in seconds.

## Principles

1. **Money first.** The most important number on a screen is the biggest thing on it (`display`). One hero number per screen.
2. **Plain words.** Say "Overdue", "Paid", "Balance due". Never accounting jargon like "receivables" or "AR ageing".
3. **Calm, not alarming.** Colour signals status, it is never decoration. Red (`status-danger`) is only for money that is late.
4. **Built for one hand.** Mobile first, 390pt wide. Main actions sit at the bottom, in thumb reach. Touch targets at least 44pt.
5. **Works for every business.** Components never assume products, services or retainers. Labels like "Item", "Service" and "Work" change with the business type; the layout does not.

## Content fundamentals

- **Amounts:** Indian grouping with "Rs": `Rs 1,50,000`, `Rs 94,500`. No decimals unless paise are non-zero. Amounts right-aligned in lists, in `body-strong`.
- **Dates:** `14 Dec 2026`. Relative when it helps action: "8 days late", "due tomorrow".
- **Status words** (always with a chip): Draft, Sent, Advance due, Partly paid, Overdue, Paid, Settled, At risk.
- **Voice:** friendly and short, like a helpful accountant friend. "Balance after this payment: Rs 1,00,000". Reminders to customers are polite by default.
- **Buttons** start with a verb: "Record payment", "Send reminder", "Preview and send".

## Visual foundations

### Colour

| Role | Tokens | Rule |
|---|---|---|
| Brand | `brand-primary`, `brand-primary-dark`, `brand-primary-soft` | One primary action per screen in `brand-primary`. The hero card on Home uses `brand-primary-dark`. |
| Text | `text-default`, `text-muted`, `text-on-brand` | Amounts are always `text-default` or a status colour, never `text-muted`. |
| Surfaces | `surface-page`, `surface-card`, `border-default` | Screens are `surface-page`; content sits on `surface-card` with a 1px `border-default`. |
| Status | `status-*` with `status-*-soft` | Chips and strips use the soft colour as background and the strong colour as text. |

Status mapping: Overdue and At risk = danger. Due soon, Advance due, cash gap = warning. Paid, Received, money in = success. Sent and info = info. Draft and Settled = neutral (`surface-page` with `text-muted`).

### Typography

Inter, one family, seven styles: `display`, `heading-1`, `heading-2`, `body`, `body-strong`, `caption`, `label`. Use tabular numbers for amounts in tables.

### Spacing and radius

A 4pt grid: `space-1` to `space-10`. Screen margins and card padding are `space-4` (16). Cards use `radius-lg`, buttons and inputs `radius-md`, chips and pills `radius-full`.

### Elevation

Flat by default: cards use borders, not shadows. Shadows only for things that float: `shadow-floating` (New invoice button) and `shadow-sheet` (bottom sheets).

## Iconography

Line icons, 24px, 2px stroke, round caps and joins (Lucide style). 20px inside strips and buttons, 18px in dense rows. Icons take the colour of the text next to them. Core set: home, invoice, users, chart, plus, back, chevron, bell, search, alert, check, send, info, sort.

## Components

Built: Button, Status chip, List row, Input field, Top bar, Bottom nav, Toggle, Stat card, Banner. See the Roadmap section for what comes next.

## Accessibility

- Text meets 4.5:1 contrast on its background; status chips use the strong colour on its soft colour.
- Status is never colour alone: every chip has a word and a dot.
- Amounts are read out in full by screen readers ("1 lakh 50 thousand rupees").
- Supports larger text sizes; layouts wrap rather than cut off.
