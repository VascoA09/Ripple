---
name: Banner Alert
status: review
version: 0.2.0
last_updated: 2026-12-17
owner: Vasco Antunes
figma: TBD
storybook: https://ripplestorybook-main.azureedge.net/?path=/docs/components-banner-alert--documentation
tags: [feedback, status]
---

# Banner Alert

A Banner Alert communicates system messages, warnings, confirmations or errors, such as maintenance windows, failed processes or connectivity issues. It sits at the top of a page or section, spans the full width of its container, grows with its content, and does not interrupt the user's work. Depending on the variant it is persistent or dismissible.

**Why it exists:** status that applies to a whole page or section needs a place that stays visible while the user keeps working. A Toast disappears and a Dialog blocks; the Banner Alert is the persistent, non-blocking middle ground.

> **Status note.** Version 0.2.0, status `review`. Target: 1.0.0 (`stable`) when published in Ripple 2.0.0, after the six pre-release fixes in [Pre-release fixes](#pre-release-fixes) land in code and the DS team approves. The version is assigned at publish (`governance/contribution-model.md`). The PoC code in `src/components/BannerAlert/` is still 0.1.0 and is superseded by this spec; do not copy it. Source: the engineering build in Storybook (read 2026-12-16) and the exploration in `Research/Banner alert/` (`brief.md`, `decisions.md`).

---

## Usage

### When to use

Use a Banner Alert for a message that applies to the whole page or a section and must stay visible while the user keeps working:

- Maintenance notices, for example a planned downtime window.
- Validation errors that affect the page or form as a whole.
- Workflow progress updates, for example that a process has started, completed or failed.

### When not to use

- A brief, passive confirmation that disappears by itself: use [Toast](toast.md).
- A message that blocks the user and requires a decision: use [Dialog](dialog.md).
- Feedback on a single field: use [Validation Message](validation-message.md) next to that field.

**Why:** each of these has its own interruption level. Using a banner for field errors moves the message away from the field; using it for decisions lets the user ignore something that needs an answer.

---

## Anatomy

```
┌─────────────────────────────────────────────────────────────────┐
│ [Icon] [Title?]                              [Buttons?] [Close?]│
│        [Message?  (may contain an inline link)]                 │
└─────────────────────────────────────────────────────────────────┘

Narrow container (actionsPlacement="auto" or "bottom"):
┌───────────────────────────────────────────┐
│ [Icon] [Title?]                   [Close?]│
│        [Message?]                         │
│                             [Buttons?]    │
└───────────────────────────────────────────┘
```

| Part | Required | Notes |
|---|---|---|
| Container | Yes | Full width of its parent. Background and border set by variant. Inline-size container for `actionsPlacement="auto"`. |
| Icon | Yes | Predefined per variant, decorative (`aria-hidden`). Only informative accepts `iconName`. |
| Variant label | Yes | Visually hidden text ("Information", "Success", "Notice", "Error") read before the title, localised through `titles`. |
| Title | No | `title` prop. |
| Message | No | `children`. May contain an inline link. Title and message are independently optional, but at least one must be present. |
| Buttons | No | `actions` slot, up to two Buttons. |
| Close button | No | Controlled by `showCloseButton` and the variant default. |

**DOM order** is always: variant label, title, message, buttons, Close, also when the buttons move to the bottom. **Why:** keyboard and screen reader order stays stable regardless of container width.

---

## Variants

| Variant | Icon (Font Awesome Regular) | Role / live | Close default | Use when |
|---|---|---|---|---|
| `informative` (default) | `circle-info` (customisable via `iconName`) | `status` / `polite` | Shown | General information, new features, process info |
| `positive` | `circle-check` | `status` / `polite` | Shown | Confirmed actions, completed processes |
| `notice` | `triangle-exclamation` | `alert` / `assertive` | Hidden | Time-sensitive warnings, deadlines, degraded service |
| `negative` | `circle-xmark` | `alert` / `assertive` | Hidden | Errors and failures that block work |

**Why the notice icon is a triangle:** a different shape separates notice from negative (both circles otherwise) without relying on colour. The engineering build uses `circle-exclamation`; see [Pre-release fixes](#pre-release-fixes).

**Why icons are fixed except informative:** the icon carries the severity. Letting teams swap it on positive, notice or negative would break that meaning. Informative has no severity to protect, so it may carry a topic icon. See Open question 2 for the allowed list.

---

## Props

| Prop | Type | Default | Required | Description |
|---|---|---|---|---|
| `variant` | `'informative' \| 'positive' \| 'notice' \| 'negative'` | `'informative'` | No | Appearance, icon, role and Close default. |
| `title` | `ReactNode` | None | No | Title above the message. |
| `children` | `ReactNode` | None | No | The message. May contain an inline link. |
| `actions` | `ReactNode` | None | No | Up to two Buttons. Use `size="s"`, `variant="outline"`, `color="neutral"`. |
| `actionsPlacement` | `'top' \| 'bottom' \| 'auto'` | `'auto'` | No | `top`: top-right, next to the content. `bottom`: bottom-right, below the content. `auto`: top, moving to bottom when the banner is narrow. |
| `showCloseButton` | `boolean` | Variant default | No | Overrides the variant default (shown for informative and positive, hidden for notice and negative). |
| `onClose` | `() => void` | None | No | Fires when the Close button is used. The banner removes itself; move focus in this callback. |
| `titles` | `BannerAlertTitles` | `{ informative: 'Information', positive: 'Success', notice: 'Notice', negative: 'Error', close: 'Close' }` | No | Localised variant labels (visually hidden) and the Close button label. |
| `iconName` | Font Awesome icon name | None | No | Informative only. Ignored on other variants. |
| `stageContent` | `boolean` | `false` | No | Renders an empty live region first, then inserts content after two animation frames so assistive technology observes the update. |

---

## States

| State | Behaviour | Notes |
|---|---|---|
| Default | Rendered with variant styling | No focus moved on render |
| Hover / Focus / Active | Applies to the inline link, Buttons and Close only | The container itself is not interactive |
| Closed | Banner removes itself and fires `onClose` | Consumer re-renders it as a fresh banner if needed |
| Staged (`stageContent`) | Empty live region for two animation frames, then content | May cause a small layout shift; SSR output needs hydration to show content |
| Disabled, loading, error | N/A | The banner reports status; it has no own interaction state. Buttons inside it carry their own states |

---

## Behaviour

### Button placement

`auto` keeps the buttons in the top-right corner and moves them to the bottom-right corner when the banner's own width drops below 40rem (container query). `top` and `bottom` fix the position. The Close button always stays top-right.

**Why a container query, not a viewport query:** the same banner can sit in a full page or a narrow side panel. Its own width decides, not the device.

### Narrow containers

When content needs more room than the container offers, the banner grows to cover its content instead of spilling over its border. Buttons keep their size and their labels do not wrap. The message keeps a minimum width of 10rem (`--banner-alert-message-min-width`), so ordinary words are not split; only text without break opportunities, such as long URLs, wraps within a word.

**Why:** shrinking buttons or wrapping their labels makes actions hard to read and tap; a slightly taller banner is the cheaper trade-off.

### Placement in a layout

Place the banner in a full-width block context. **Why:** the root is an inline-size container (needed for `auto`), so inside a shrink-to-fit parent, such as an inline element or a flex row without a width, it collapses.

### Dismissal

| Variant | Close | Why |
|---|---|---|
| Informative | Let the user close it | Information stays useful only until read |
| Positive | Let the user close it | The confirmation is no longer needed once read |
| Notice | Optional; allow only when not urgent | An urgent warning must stay until acted on |
| Negative | Do not allow closing | It persists until the problem is resolved |

Banners that persist until a condition changes are rendered by the consumer for as long as the condition is true.

### Multiple banners

- **Same cause, one banner.** Merge banners with one cause into a single banner with a count in the title ("4 invoices failed validation"). **Why:** four identical banners push content down and announce four times.
- **Different sources: stack.** Order by severity (negative, notice, positive, informative), show at most 3, and use `--spacing-75` between banners. **Why:** the most serious issue is read first, and the page content stays visible.
- **Focus when one closes.** Move focus to the next banner in the stack, else the previous one, else the element before the stack. **Why:** the component leaves focus on close to the consumer; a shared rule keeps stacks predictable.

This is guidance only. A stacking pattern is not planned until product evidence shows 3 or more banners at once are common (see Open question 1 and `Research/Banner alert/decisions.md`).

---

## Design Tokens

Semantic tokens are the Ripple 2.0.0 set defined in `src/tokens/themes.css`, `primitives.css` and `typography.css` and documented in `foundations/themes.md`. Component tokens take their layout values from the engineering build (read 2026-12-16), remapped onto the Ripple 2.0.0 semantic tokens.

### Component tokens

| Token | Value | Purpose |
|---|---|---|
| `--banner-alert-border-width` | `var(--border-width-100)` | Border width |
| `--banner-alert-border-radius` | `var(--border-radius-200)` | Corner radius |
| `--banner-alert-padding` | `calc(var(--spacing-75) - var(--banner-alert-border-width))` | Inner padding, 12px including border |
| `--banner-alert-gap` | `var(--spacing-50)` | Gap between icon, content, buttons and Close |
| `--banner-alert-message-min-width` | `10rem` | Minimum message width before the banner grows (literal, see Open question 6) |
| `--banner-alert-actions-gap` | `var(--spacing-50)` | Gap between Buttons |
| `--banner-alert-bottom-actions-gap` | `var(--spacing-100)` | Gap above Buttons when placed at the bottom |
| `--banner-alert-bottom-actions-padding-start` | `var(--spacing-250)` | Aligns bottom Buttons with the text column |
| `--banner-alert-title-color` | `var(--text-loud)` | Title colour |
| `--banner-alert-text-color` | `var(--text)` | Message colour |
| `--banner-alert-link-color` | `var(--text-link)` | Inline link colour (underlined) |

### Variant tokens

| Variant | Background | Border | Icon |
|---|---|---|---|
| Informative | `--background-primary-softest` | `--border-primary` | `--icon-accent` |
| Positive | `--background-positive-softest` | `--border-positive` | `--icon-positive` |
| Notice | `--background-notice-softest` | `--border-notice` | `--icon-notice` |
| Negative | `--background-negative-softest` | `--border-negative` | `--icon-negative` |

**Why icon tokens:** status icons map to the semantic `--icon-*` token per variant, never to a `--text-*` token or a `--color-*` primitive. **Why:** icon and text colours can diverge (for example in dark mode), and Ripple keeps one semantic family per role.

### Typography

| Element | Font size | Weight | Line height |
|---|---|---|---|
| Title | `--font-size-80` (14px) | `--font-weight-semibold` | `--font-line-height-body` |
| Message | `--font-size-80` (14px) | `--font-weight-regular` | `--font-line-height-body` |

These match the Ripple `typography-caption-semibold` (title) and `typography-caption` (message) roles, with banner colours instead of `--text-soft`.

**Why 14px:** banners sit above dense ERP content; 16px makes them compete with page headings and push content down. The engineering build renders 16px with a bold title; see [Pre-release fixes](#pre-release-fixes).

---

## Accessibility

- **Role:** the live region (`role="status"` + `aria-live="polite"` for informative and positive; `role="alert"` + `aria-live="assertive"` for notice and negative) wraps the variant label, title and message only, not the Buttons or Close. **Why:** button labels are not part of the message, and future content (details, Show more) must not re-announce the banner.
- **Staging:** `stageContent` stages the same element that carries the live region.
- **Meaning not by colour alone:** the visually hidden variant label and the icon shape carry severity. Do not start the title with the same word ("Error: ..."), because the label already announces it.
- **Keyboard:** Tab reaches the inline link, Buttons and Close in DOM order. Close is a native `button` and works with Enter and Space. No Escape handling: the banner is not modal.
- **Focus:** no focus move on render. On close the banner is removed, so move focus in `onClose` to a suitable element (see Multiple banners).
- **Touch target:** Close has a 44×44px hit area while its visual stays a small icon Button, with a spacing buffer so the hit area never overlaps the title. Buttons in `actions` follow the Button spec. **Why:** Ripple's internal standard is 44px; the engineering build is 32×32px (see Pre-release fixes).
- **Contrast:** text meets 4.5:1 on every variant background (verified by engineering per Storybook). Inline links are underlined so they do not rely on colour.
- **Motion:** the component has no animation. Any future expand or enter animation must respect `prefers-reduced-motion`.
- **Dragging (2.5.7):** N/A, no drag interaction.

---

## Content Guidelines

- **Title:** sentence case, under 50 characters, states what happened ("Payroll export failed"). Use a count when merging ("4 invoices failed validation").
- **Message:** the first sentence states the problem and its consequence; the rest explains what to do. **Why:** users scan the first sentence, and narrow screens make the rest long.
- **Buttons:** verb-first labels ("Retry export", "Review invoices"). At most two. Never truncate a label.
- **Identifiers:** never truncate document IDs or other values the user needs to act on.
- **Links:** one inline link at most, with text that makes sense out of context (not "click here").

---

## Related Components

- [Toast](toast.md): transient feedback that disappears by itself. Use a banner when the message must stay.
- [Dialog](dialog.md): blocking, requires a decision. Use a banner when the user can keep working.
- [Validation Message](validation-message.md): feedback on one field. Use a banner for page- or form-level errors.
- [Button](button.md): used in the `actions` slot and for Close.

---

## Pre-release fixes

Must land in the engineering build before Ripple 2.0.0 ships and before this spec moves to `stable`. Source: `Research/Banner alert/decisions.md` (2026-12-16).

| # | Fix | Why now |
|---|---|---|
| 1 | Title and message at `--font-size-80` (14px), title `--font-weight-semibold` (build: `--font-size-100`, `--font-weight-bold`) | Visual consistency with dense ERP pages |
| 2 | Move `role` / `aria-live` from the root to the message element (variant label, title, message); `stageContent` stages that element | Free before release; breaking for tests that query by role after release |
| 3 | Close: 44×44px hit area with spacing buffer (build: 32×32px) | Ripple touch-target standard |
| 4 | Notice icon `triangle-exclamation` (build: `circle-exclamation`) | Shape distinguishes notice from negative |
| 5 | `iconName`: an allowed list or a documented usage rule | Restricting in code after release would be breaking |
| 6 | Use Ripple 2.0.0 token names: `--text-*`, `--background-*`, `--border-*`, `--icon-*`, `--font-line-height-body` (build: `--color-text-loud`, `--color-primary-softest`, `--color-text-accent` for icons, `--line-height-body`) | The build uses a different token vocabulary from Ripple 2.0.0; icons use text tokens |

---

## Migration from 0.1.0

0.1.0 was a draft and never stable, but teams may have used it.

| 0.1.0 | 0.2.0 | Step |
|---|---|---|
| `children` required | `children` optional; title or message required | None |
| `title: string` | `title: ReactNode` | None |
| Close rendered when `onClose` is set; consumer hides the banner | Close follows `showCloseButton` and the variant default; banner removes itself | Set `showCloseButton` where you relied on `onClose` alone (notice, negative); stop hiding the banner manually |
| Buttons below the message, right-aligned | `actionsPlacement="auto"`: top-right, bottom when narrow | Set `actionsPlacement="bottom"` to keep the old layout |
| Close label "Close banner" | `titles.close`, default "Close" | Pass `titles` for localisation |
| Icons fixed on all variants | `iconName` on informative | None |
| Live region on the root | Live region on the message element | Query the root by class or test id, not by role |

**Breaking** for consumers relying on `onClose` to show the Close button on notice or negative, and for tests that query the banner root by role.

---

## Planned (before or after 1.0.0)

Additive, from the exploration (`Research/Banner alert/banner-alert-exploration.html`, `brief.md`):

- `details` slot with `defaultExpanded`, for structured content such as a list of affected items.
- `maxLines` truncation for narrow containers, using a new ExpandableText component (spec first).

Versioning: specced before publish, they become 0.3.0 and fold into 1.0.0; added after publish, they become 1.1.0.

---

## Open Questions

1. Do Unit4 products show 3 or more banners at once often enough to justify a stacking pattern? Owner: Vasco Antunes, via product screenshots. (Evidence today: N=0.)
2. Which icons may `iconName` use on informative banners? Owner: Ripple DS team with engineering.
3. Is announcement noise from several assertive banners on one page acceptable without a stack? Owner: accessibility review.
4. Does the engineering build adopt the Ripple 2.0.0 token vocabulary for every component, or only for Banner Alert? The build's CSS uses `--color-*` names that Ripple 2.0.0 does not define. Owner: Ripple DS team with engineering.
5. Token gap: no size token for the 44px touch target (sizes jump from `--size-250` 40px to `--size-300` 48px). Proposed: `size.target.minimum`. Owner: Ripple DS team.
6. Token gap: the 40rem container threshold for `auto` placement and the 10rem message minimum are literals. Ripple has viewport breakpoints only. Add a container breakpoint token or document the literals? Owner: Ripple DS team with engineering.
7. Non-text contrast: do variant icons and borders meet 3:1 against their backgrounds? Owner: engineering to verify.

---

## Changelog

| Version | Date | Change |
|---|---|---|
| 0.2.0 | 2026-12-16 | **Breaking.** Rewritten to match the engineering build for Ripple 2.0.0: optional title and message, `showCloseButton` with variant defaults, self-removal on close, `actionsPlacement`, `titles`, `iconName` (informative), `stageContent`, visually hidden variant label. Adds pre-release fixes (14px text, live region on message, 44px close, triangle notice icon, `iconName` guidance, Ripple 2.0.0 token names) and multiple-banner guidance. Status `review`; becomes 1.0.0 when published stable in Ripple 2.0.0. |
| 0.1.0 | 2026-03-19 | Initial draft. |
