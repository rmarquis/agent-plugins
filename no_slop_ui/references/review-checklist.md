# UI Review Checklist

Apply the checks relevant to the surface and skip the rest. Record anything you could not test; do not count it as passed. Visual defaults apply only where the product leaves the choice open.

## Task and product fit

- [ ] The main task is obvious, and the layout supports it: scan, compare, edit, decide, or navigate.
- [ ] The first screen is the product itself, unless a landing page was requested.
- [ ] Existing components, tokens, and recognisable cues are preserved.
- [ ] Every metric, chart, and badge answers a real user question.

## Layout

- [ ] Nothing is clipped or overlapping at about 375, 768, and 1280px wide, or at 200% zoom.
- [ ] Realistic data fits: long names, large numbers, many rows, translated text.
- [ ] Columns, icons, and text baselines line up.
- [ ] Each card or nested group marks a distinct item, scope, or action.

## States and behaviour

- [ ] The main action works, and its visible result matches the underlying state.
- [ ] Loading, empty, filtered-to-nothing, error, disabled, and selected states exist where applicable.
- [ ] Errors say what happened and how to recover; user input survives them.
- [ ] Destructive or access-changing actions state their consequences first.
- [ ] State changes do not make the layout jump.

## Accessibility

- [ ] Everything interactive works by keyboard, in a logical order, with visible focus.
- [ ] Inputs have visible labels; icon-only controls have accessible names.
- [ ] Text and controls meet the contrast targets in `colour.md`, in every supported theme.
- [ ] Meaning never depends on colour alone.
- [ ] Touch targets are comfortable (about 44px), and horizontal controls do not trap page scrolling.
- [ ] Reduced-motion preferences are honoured.

## Visual style

- [ ] No decoration competes with the task: glass, gradients, glows, heavy shadows.
- [ ] Type size, radius, spacing, and icons are consistent and fit the screen's density.
- [ ] Hover and transition effects are subtle and do not move content.

## Copy

- [ ] Headings name the task or result; buttons name the action.
- [ ] No slogans, filler, redundant subtitles, or repeated totals.
- [ ] No prompt fragments, implementation notes, or unlabelled sample data.
- [ ] Necessary guidance, warnings, and permissions remain.

## Verdict

- **PASS**: the task works, and the applicable checks have evidence.
- **REVISE**: a relevant check fails, or a critical interaction is unverified. Name the smallest fix or test needed.
- **ESCALATE**: a consequential product decision cannot be resolved from the brief or project. Ask about it, and keep existing behaviour meanwhile.
