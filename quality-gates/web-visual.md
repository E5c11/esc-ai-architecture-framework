---
id: QG-WEB-VISUAL
type: guide
layer: quality-gates
platform: [web]
architecture: [web-app, web-content, web-spa]
requires: [QG-WEB-TESTING, PLAT-WEB-DS-LAYOUT, PLAT-WEB-DS-COMPONENT]
related: [PLAT-WEB-DS-FEEDBACK, QG-WEB-APP-REVIEW-CHECKLIST]
tags: [testing, visual, screenshots, playwright, responsive, review, gate]
status: active
---

# Web Visual Gate

Type checks, unit tests and a build say nothing about how a page looks. On mobile, the launch check and hands-on device
passes catch what tests miss; this is the web counterpart, in two steps: screenshots an automated task takes and reads, and
a person's (or the orchestrator's) look at the deployed dev site before the shipping merge (`PLAT-WEB-DS-LAYOUT-06`).

## Screenshots in the gate

```rule
id: QG-WEB-VISUAL-01
statement: A web app MUST have a Playwright screenshot suite that opens the preview route (`PLAT-WEB-DS-COMPONENT-PREVIEW-01`) and every page that renders without a session, at 390×844 and 1280×800, and fails on a sideways page scroll, on an element wider than the viewport, and on a text node that overlaps a border of its box. It runs in the task's final gate, against `next dev` (or a server with the preview flag on), since production builds hide the preview route.
type: hard
scope: behavior
enforced_by: [executor, ci]
evidence: exercised
violation_message: Violates QG-WEB-VISUAL-01 — add the changed page or state to the screenshot suite at 390 and 1280 px and make it pass.
```

The automatic checks are cheap and catch the common breakage:

```typescript
// e2e/visual.spec.ts
for (const size of [{ width: 390, height: 844 }, { width: 1280, height: 800 }]) {
  test(`preview at ${size.width}`, async ({ page }) => {
    await page.setViewportSize(size);
    await page.goto('/preview');
    const sideways = await page.evaluate(() => document.documentElement.scrollWidth > window.innerWidth);
    expect(sideways).toBe(false);
    await page.screenshot({ path: `test-results/visual/preview-${size.width}.png`, fullPage: true });
  });
}
```

```rule
id: QG-WEB-VISUAL-02
statement: An executor that changed what a page shows MUST open the screenshots it produced for the changed pages and states, compare them with `PLAT-WEB-DS-LAYOUT`'s visual checklist and `PLAT-WEB-DS-FEEDBACK`'s checklist, fix what fails, and list in its summary what it looked at and what it could not see.
type: hard
scope: behavior
enforced_by: [executor]
evidence: exercised
violation_message: Violates QG-WEB-VISUAL-02 — look at the screenshots of the changed pages against the checklists and say what you saw.
```

Pixel-diff baselines are optional: they help a stable design, but they churn while a design is changing. The checks above
and a human-readable look matter more than a byte-for-byte match.

## Before the shipping merge

```rule
id: QG-WEB-VISUAL-03
statement: Before a change that affects what pages show merges to the branch that deploys to production, someone MUST look at the deployed dev or preview site at 390 px and at desktop width, signed in as each affected role, and record what was seen.
type: hard
scope: behavior
enforced_by: [reviewer]
evidence: exercised
violation_message: Violates QG-WEB-VISUAL-03 — check the deployed dev site at phone and desktop width as each affected role before the shipping merge.
```
