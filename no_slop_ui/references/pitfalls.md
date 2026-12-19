# Common Pitfalls

Patterns that make an interface look generic or get in the way of the task, with a default replacement. They apply mainly to operational screens. Established branding, product conventions, and user requirements take precedence.

## Layout

| Avoid | Prefer |
|---|---|
| Hero section inside an internal tool | One clear title, then the content |
| Metric-card grid as the default dashboard | The main content first; only metrics that inform a decision |
| Charts, activity feeds, or side rails that fill space | Nothing, or data the user needs |
| Cards for records the user must compare | A table or aligned rows |
| Cards nested to separate individual fields | Spacing or a divider; a group only for a distinct scope or action |
| Sidebar floating in a rounded shell | A fixed sidebar with a dividing border |
| Large empty areas meant to look expensive | Consistent spacing suited to the content density |
| Desktop layout squeezed or stacked into one long mobile scroll | A layout reconsidered for the small screen, main task first |
| Arbitrary mix of centred and left-aligned content | One alignment per region |

## Components

| Avoid | Prefer |
|---|---|
| Glass or frosted panels | A solid surface with a subtle border |
| Pill shapes on everything | Restrained radius; pills only where they carry meaning |
| Placeholder text or floating labels as the only label | A visible label above the field |
| Focus outline removed or barely visible | A clear `:focus-visible` ring |
| Clickable `div` elements | Native buttons and links |
| Status shown by colour or a dot alone | Text, with an optional icon or colour |
| Navigation badges without real data | No badge |
| Decorative icon tiles beside every heading | Icons only where they aid recognition |
| Actions that appear only on hover | Actions also reachable by touch and keyboard |

## Typography and copy

| Avoid | Prefer |
|---|---|
| Small uppercase eyebrow above every heading | A heading that stands alone |
| Uppercase, letter-spaced labels everywhere | Sentence case |
| Gradient text | A solid colour |
| Hero-scale type in a compact screen | Product-scale type with clear hierarchy |
| Extra typefaces without a reason | One family, plus mono if needed |
| Slogans: "Operational clarity without the clutter" | A direct label: "Open incidents" |
| Filler: seamless, supercharge, unlock, command center | What the thing does |

## Colour and depth

| Avoid | Prefer |
|---|---|
| Decorative gradients, background blobs, or glows | Solid surfaces |
| Purple-to-blue or cyan-on-navy as an automatic "tech" look | A colour drawn from the product or subject |
| Several accents competing for attention | One accent, plus semantic status colours |
| Large blurred shadows on ordinary cards | A border or a very light shadow |
| Low-contrast grey text | Text that meets the contrast targets in `colour.md` |

## Motion

| Avoid | Prefer |
|---|---|
| Cards or navigation that move or scale on hover | A change of background, border, or text colour |
| Bounce, spring, or parallax effects | 100–200ms ease |
| Staggered entrance animations on page load | Content shown immediately |
| Spinners that shift the layout when content arrives | Reserved space or a matching skeleton |

## Example

```html
<!-- Avoid: eyebrow, slogan, and a description of the design -->
<small>TEAM COMMAND</small>
<h2>One place to track what matters today.</h2>
<p>A focused layout that keeps your team aligned.</p>

<!-- Prefer: name the content and show its state -->
<h2>Blocked releases</h2>
<p>2 of 8 releases</p>
```
