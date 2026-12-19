# Colour

Use the project's theme, CSS variables, or tokens first. Use this file only when none exist.

## Choosing

1. Start with neutrals for background, surface, border, and text.
2. Add one accent, drawn from the brand, subject, or audience. Use it for primary actions, links, and selection.
3. Reserve success, warning, and danger colours for those meanings, always with text or an icon.
4. Name tokens by role, not hue: `--accent`, not `--blue`.
5. For themes, honour the user's explicit choice, then the system preference. Support both modes only if the product needs them, and check each separately.

## Contrast targets (WCAG AA)

- Body text: at least 4.5:1 against its actual background.
- Large text (24px, or about 18.7px bold): at least 3:1.
- Focus indicators, and the borders or icons needed to identify a control: at least 3:1.

Calculate the ratios for the final colours, including hover, selected, and muted text.

## Neutral starting point

A fallback, not a house style. Replace the accent with one that suits the product.

| Token | Light | Dark | Use |
|---|---|---|---|
| `--background` | `#f8f9fa` | `#141618` | Page |
| `--surface` | `#ffffff` | `#1e2124` | Panels, tables, inputs |
| `--border` | `#d9dde1` | `#363b40` | Decorative dividers |
| `--border-control` | `#7c858e` | `#7d8790` | Input and control outlines |
| `--text` | `#1c2024` | `#eceef0` | Main text |
| `--text-muted` | `#59626b` | `#a5adb5` | Secondary text |
| `--accent` | `#0b6158` | `#5cc4b5` | Primary actions, links, focus |
| `--on-accent` | `#ffffff` | `#10201d` | Text on accent |
| `--success` | `#1c6b3a` | `#6cc78c` | Success text and icons |
| `--warning` | `#855000` | `#e0ad4f` | Warning text and icons |
| `--danger` | `#b3261e` | `#f2938c` | Error text and icons |
