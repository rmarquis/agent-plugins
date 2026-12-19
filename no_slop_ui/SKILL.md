---
name: no-slop-ui
description: "Design, build, or review user interfaces so they fit the product and the user's task instead of looking like generic AI output. Use for dashboards, forms, tables, app screens, and web pages: layout, hierarchy, missing states, responsive behaviour, accessibility, and UI copy. Works with any framework or design system."
---

# No Slop UI

Design for the person using this product. Find the decision or action the screen must support, preserve what already works, and leave out decoration that does neither.

Adapted from [no-slop-ui](https://github.com/LeoStehlik/no-slop-ui) by Leo Stehlik (MIT, see [`LICENSE`](LICENSE)). This version is stack-neutral.

## When to use

- The user asks to design, build, restyle, or polish a visible interface.
- The user asks for a UI review, or says a screen looks generic or AI-generated.
- Not for backend work, infrastructure, diagrams, slides, standalone copywriting, or general code review.

## Precedence

When rules conflict, the higher one wins:

1. Explicit user requirements, accessibility, security, localization, and data correctness.
2. The product's existing design system, components, and conventions.
3. The brief, audience, and source material.
4. The defaults in this skill.

The defaults only fill gaps. If the product deliberately uses pills, gradients, or a serif typeface, keep them. If following a higher rule causes a visible tradeoff, explain it.

## Workflow: build

1. **Find the task.** State who uses the screen and what they must decide or do. Resolve ambiguity from the brief and code first; ask one focused question only if the answer would change the design ("Do operators compare many releases or investigate one at a time?").
2. **Look before designing.** Read an adjacent screen, the tokens, the components, and the real data. Reuse them. Ask before changing a shared component or token outside the task.
3. **Choose a layout from the task.** Comparing many items needs aligned columns. Investigating one needs its detail and history. An irreversible or access-changing action needs its consequences visible before confirmation.
4. **For a new product without a visual system,** take one concrete cue from the brief, audience, or subject matter. Check that it works on a second screen or state before making it a pattern. Use the defaults below for the rest, and [`references/colour.md`](references/colour.md) for colour.
5. **Build every applicable state:** loading, empty, filtered to nothing, error, disabled, selected, long content.
6. **Check the result** in a running or rendered version, using [`references/review-checklist.md`](references/review-checklist.md). Fix what fails, then report what you verified and what you did not.

## Workflow: review

1. Identify the user's main task, then inspect the screen at phone, tablet, and desktop widths. If you can only read the code, say so.
2. Apply the [checklist](references/review-checklist.md), and consult [`references/pitfalls.md`](references/pitfalls.md) for specific patterns and their replacements.
3. Report findings most harmful first. For each: where it is, how it hurts the user, and the smallest useful fix. Put blocked tasks, accessibility failures, and missing states before visual style.
4. Give a verdict: **PASS**, **REVISE**, or **ESCALATE**, as defined in the checklist.
5. Change code only if the user asked for fixes.

A pattern is not a defect merely because it appears in the pitfalls list. Flag it when it competes with the task, breaks the product's conventions, or fills space without a purpose.

## Choosing technology

1. Reuse the project's framework and component system.
2. Use a native HTML element or platform control when its semantics fit.
3. Use an accessible component library for complex behaviour (dialogs, menus, comboboxes), preferring one already installed.
4. Write a custom component only for a genuinely specific need.

Do not add a framework, component library, font, icon set, or charting package for visual polish alone. For a new project, choose the least machinery that supports the required behaviour, and respect any stack the user names.

## Default visual language

For operational screens (dashboards, admin, tables, forms) where the product leaves the choice open. Marketing, editorial, and entertainment surfaces can be more expressive, but the expression should come from the subject.

| Element | Default |
|---|---|
| Spacing | One scale: 4, 8, 12, 16, 24, 32px |
| Typography | One sans family, optional mono for code and identifiers; 14–16px body; hierarchy from size and weight |
| Surfaces | Solid backgrounds; subtle 1px borders |
| Radius | 6–10px for controls, 8–12px for cards |
| Shadow | None, or at most `0 2px 8px rgba(0,0,0,0.08)` |
| Sidebar | Fixed, about 240–260px, solid, with a 1px dividing border |
| Buttons | Solid fill or simple border; one primary action per area |
| Inputs | Visible label above the field, solid border, clear focus ring |
| Icons | 16–20px, one consistent set, used to aid recognition |
| Motion | 100–200ms ease on colour or opacity; honour `prefers-reduced-motion` |

## Content and copy

- Headings name the task or result. Use a question only where the user answers it.
- Buttons name the action: "Send invite", not "Continue".
- Try removing each subtitle, wrapper, badge, and repeated count. Keep it if removal loses a distinction, an instruction, an accessible name, or a recovery action: "2 of 8" explains a filter; "All 8" may only repeat a total.
- Separate metadata with spacing, alignment, or short labels, not middle dots or em dashes. Leave supplied text and identifiers intact.
- Keep prompt fragments, design reasoning, and implementation notes out of the interface.
- Never invent metrics, testimonials, activity, or charts to fill space. Label sample data and simulated actions.

## Iterating

- When comparing before and after, use the same data, order, filters, selection, viewport, and theme. Disclose any deliberate difference.
- After each change, check that earlier approved decisions still hold in another state or screen.
- Keep changes within the requested surface. This skill does not authorize deploying, publishing, or altering unrelated code.
