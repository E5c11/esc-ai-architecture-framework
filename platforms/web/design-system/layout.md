---
id: PLAT-WEB-DS-LAYOUT
type: guide
layer: platforms
platform: [web]
architecture: [web-app, web-content]
requires: [PLAT-WEB-DS-THEME, PLAT-WEB-DS-COMPONENT]
related: [PLAT-WEB-A11Y, QG-WEB-APP-REVIEW-CHECKLIST]
tags: [design-system, layout, page-shell, spacing, gutter, tables, responsive, mobile, visual-check]
status: active
---

# Design System — Page Layout, Spacing and Tables

`PLAT-WEB-DS-THEME` says every spacing value comes from a token, and `PLAT-WEB-DS-COMPONENT` says where shared components
live. Neither says how a page is framed. Left to each page, the frame drifts: every route copies its own container classes,
one page forgets them and runs edge to edge, tables are written bare and their text sits on the dividers, and the app bar
grows until it fills half a phone screen. Mobile avoids this because every screen goes through the design system's
scaffold and `Spacing` constants; these rules give a web app the same single frame.

## One page shell

```rule
id: PLAT-WEB-DS-LAYOUT-01
statement: Every page's content MUST be framed by one shared page-shell component (in `components/ui/`) that owns the horizontal gutter, the content width and the vertical rhythm, all from tokens. No route or feature component sets its own page container (`mx-auto`, `max-w-*`, page padding on `<main>`); a page only chooses one of the shell's named widths.
type: hard
scope: structure
enforced_by: [executor, reviewer, ci]
evidence: exercised
violation_message: Violates PLAT-WEB-DS-LAYOUT-01 — frame the page with the shared page shell and pick one of its widths; do not hand-write a page container.
```

- The shell renders the page's single `<main>` landmark. A drift test asserts that no file outside the shell renders `<main`
  or a page-level `max-w-*` container, so a new page cannot skip it.
- Name widths by purpose, few of them: e.g. `reading` (forms, lists, detail pages), `wide` (two-column tools, data
  tables), `narrow` (sign-in and other single cards).
- The app bar, any sub-bar and the footer use the same gutter token and the same outer edges, so content lines up with the
  header at every width.

## Spacing comes from the scale, and nothing touches a border

```rule
id: PLAT-WEB-DS-LAYOUT-02
statement: Gutters, card padding, gaps between sections and the padding inside bordered or divided elements (cards, list rows, table cells, chips) MUST come from the spacing tokens. Text MUST never touch a border, divider or the viewport edge — every bordered or divided element has inner padding on the sides its content meets.
type: hard
scope: behavior
enforced_by: [executor, reviewer]
evidence: exercised
violation_message: Violates PLAT-WEB-DS-LAYOUT-02 — use the spacing tokens and give the element inner padding so its text does not sit on the border or divider.
```

Define a small scale in the theme (`--spacing-gutter`, `--spacing-card`, `--spacing-section`, `--spacing-row`) and use the
same values the mobile app's `Spacing` uses where the product has both, so the two feel alike.

## Tables go through one shared component

```rule
id: PLAT-WEB-DS-LAYOUT-03
statement: Data tables MUST be built with one shared table component that sets cell padding from the spacing tokens, aligns numbers to the end, keeps header and body columns aligned, and on narrow screens either stacks each row as a labelled card or scrolls inside its own container. A table MUST never make the page scroll sideways.
type: hard
scope: structure
enforced_by: [executor, reviewer]
evidence: exercised
violation_message: Violates PLAT-WEB-DS-LAYOUT-03 — build the table with the shared table component (padded cells, end-aligned numbers, a narrow-screen layout).
```

Sortable column headers are buttons that look like headers (not underlined links), with the sort direction shown by an icon
and `aria-sort`.

## The app bar on a phone

```rule
id: PLAT-WEB-DS-LAYOUT-04
statement: At 390×844 the fixed app chrome (banners, app bar, sub-bars) MUST take no more than a quarter of the viewport height, show no raw scrollbar, and keep every destination reachable (a menu or a scrolling row without a visible scrollbar).
type: soft
scope: behavior
enforced_by: [reviewer]
evidence: exercised
violation_message: Violates PLAT-WEB-DS-LAYOUT-04 — compact the app bar on narrow screens so the content gets the screen.
```

## Hierarchy on the page

```rule
id: PLAT-WEB-DS-LAYOUT-05
statement: Each page MUST have exactly one `h1`, styled larger than its section headings, followed by sections in a consistent order (title and context, the main task, secondary lists). A destructive action (archive, remove, delete) MUST look different from neutral actions and sit apart from the primary one.
type: soft
scope: behavior
enforced_by: [reviewer]
evidence: exercised
violation_message: Violates PLAT-WEB-DS-LAYOUT-05 — give the page one clear h1 and keep destructive actions visually distinct.
```

## Breakpoints, text sizes and navigation

```rule
id: PLAT-WEB-DS-LAYOUT-07
statement: Breakpoints MUST be named tokens (a phone, tablet and desktop step at most) and styles written phone first; every page MUST work at 390, 768 and 1280 px wide without sideways scrolling or clipped controls.
type: hard
scope: behavior
enforced_by: [executor, reviewer]
evidence: exercised
violation_message: Violates PLAT-WEB-DS-LAYOUT-07 — use the named breakpoints, write phone first, and make the page work at 390, 768 and 1280 px.
```

```rule
id: PLAT-WEB-DS-LAYOUT-08
statement: Text MUST use the theme's type scale (a handful of named roles: page title, section title, body, label, caption); sentences a person reads are set at the body role (16 px for a new product; a product that mirrors an existing app theme may keep that theme's body size, at least 14 px), and the caption role is kept for short labels and metadata, never for paragraphs or instructions.
type: hard
scope: behavior
enforced_by: [executor, reviewer]
evidence: exercised
violation_message: Violates PLAT-WEB-DS-LAYOUT-08 — use the type scale and set sentences at body size, not caption size.
```

```rule
id: PLAT-WEB-DS-LAYOUT-09
statement: The app bar MUST mark the current destination (`aria-current="page"` and a visible state); a page two or more levels below a destination MUST show a breadcrumb trail of real page names (not "This class"); going back MUST return to the list as it was left (filters, page, scroll), kept in the URL by `PLAT-WEB-URL-STATE`.
type: soft
scope: behavior
enforced_by: [reviewer]
evidence: exercised
violation_message: Violates PLAT-WEB-DS-LAYOUT-09 — mark the current destination, name the breadcrumb steps, and keep list state in the URL so back returns to it.
```

## Look at it before it ships

```rule
id: PLAT-WEB-DS-LAYOUT-06
statement: A change to what a page shows MUST be looked at in a real browser at phone width (390 px) and desktop width (1280 px or wider) before it merges to the branch that ships, against the checklist below; the screenshots or the findings are recorded with the change. Type checks, unit tests and a build do not show layout.
type: hard
scope: behavior
enforced_by: [reviewer]
evidence: exercised
violation_message: Violates PLAT-WEB-DS-LAYOUT-06 — check the changed pages in a browser at 390 px and at desktop width and record what you saw.
```

An automated task that cannot sign in meets this through the preview route (`PLAT-WEB-DS-COMPONENT-PREVIEW-01`) and the
screenshot gate (`QG-WEB-VISUAL`): it looks at the screenshots it produced and says what it saw. The reviewer still checks
the deployed dev site before the merge that ships, the web counterpart of a hands-on device pass.

### Visual checklist

- [ ] Content has a side gutter at every width and lines up with the app bar.
- [ ] No text touches a border, divider or the screen edge; table cells and list rows are padded.
- [ ] No sideways page scroll at 390 px; tables stack or scroll in their own box.
- [ ] The app bar takes at most a quarter of a phone screen; no raw scrollbars.
- [ ] One `h1` per page; section headings smaller; captions readable (not the smallest size for sentences).
- [ ] Primary action obvious; destructive actions distinct.
- [ ] Empty, loading and error states framed like the rest of the page (`PLAT-WEB-DS-FEEDBACK-STATES-01`).
- [ ] Works at 390, 768 and 1280 px; sentences at body size; current destination marked; breadcrumbs named.
