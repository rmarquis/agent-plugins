# Marp appendix

How to implement the Lean Deck rules in a [Marp](https://marp.app) deck (`slides.md` plus a custom theme CSS).

## Skeleton

```markdown
---
marp: true
theme: mytheme
paginate: true
html: true
title: Project — one-line description
footer: 'Project · context'
---

<!-- _class: lead -->
<!-- _paginate: false -->
<!-- _footer: '' -->

# Project

<p class="subtitle">Why/how … (the promise)</p>

<p class="meta">Org A × Org B<br>
Name, Name (Org A) · Name, Name (Org B) · Month Year</p>

<!--
Promise (the subtitle): by the end, you'll know …
Then: the outline in one sentence.
-->

---

## Plain label

…

<!--
Speaker notes: one short line per point.
If asked about X: …
-->
```

- `html: true` in the front matter **and** `--html` on the CLI; the components below are raw HTML.
- Speaker notes are HTML comments (`<!-- … -->`) at the end of a slide.
- Directives that start with `_` apply to the current slide only (`_class`, `_paginate`, `_footer`).
- Leave a blank line between an HTML tag and Markdown inside it, otherwise Marp treats the Markdown as raw text.

## Render and check

```bash
# live preview, reloads on save
npx @marp-team/marp-cli -s . --theme theme/mytheme.css --html
# HTML / PDF
npx @marp-team/marp-cli slides.md --theme theme/mytheme.css --html --allow-local-files -o slides.html
npx @marp-team/marp-cli slides.md --theme theme/mytheme.css --html --allow-local-files --pdf -o slides.pdf
# one PNG per slide, to inspect each slide for overflow
npx @marp-team/marp-cli slides.md --theme theme/mytheme.css --html --allow-local-files --images png -o out/slide.png
```

`--allow-local-files` lets the headless browser read local images. PDF and PNG export need Chrome or Chromium (`CHROME_PATH` if Marp can't find one). After each change, look at the rendered slides: Marp clips overflowing content silently.

## Theme components

Put the components in the theme, never inline per slide. Inline `style=""` is fine for one-off positioning (a mascot, widths in a ladder), not for reusable looks. The colour variables are placeholders; map them to the brand.

```css
/* @theme mytheme */
@import 'default';

:root {
  --accent: #208E18;  --accent-light: #E8F4E6;    /* main colour */
  --accent2: #F69100; --accent2-light: #FFF1DE;   /* second colour */
  --ink: #1F2A1E; --muted: #5B6770; --bad: #E2231A;
}

section { font-size: 30px; color: var(--ink); padding: 56px 70px 50px; }
h2 { font-size: 42px; color: var(--accent); }
h3 { font-size: 28px; color: var(--accent2); margin: 6px 0; }

/* layouts */
.cols    { display: grid; grid-template-columns: 1fr 1fr; gap: 36px; }
.cols-3-2 { display: grid; grid-template-columns: 3fr 2fr; gap: 32px; align-items: center; }
.cols-2-3 { display: grid; grid-template-columns: 2fr 3fr; gap: 32px; align-items: center; }
.cols3   { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 24px; }
.card { border-radius: 12px; padding: 14px 20px; background: var(--accent-light); border-left: 6px solid var(--accent); }
.card.alt  { background: var(--accent2-light); border-left-color: var(--accent2); }
.card.grey { background: #F2F3F4; border-left-color: var(--muted); }
.small { font-size: 19px; color: var(--muted); }
.center { text-align: center; }

/* big number, stacked numbers */
.big { font-size: 110px; font-weight: 800; line-height: 1; color: var(--accent2); }
.num { font-size: 56px; font-weight: 800; line-height: 1; color: var(--accent); }
.lbl { display: block; font-size: 20px; color: var(--muted); margin-bottom: 12px; }

/* proportional bar */
.split { display: flex; height: 46px; border-radius: 10px; overflow: hidden; font-size: 20px; font-weight: 800; color: #fff; }
.split div { display: flex; align-items: center; padding-left: 12px; white-space: nowrap; }
.split .a { background: var(--accent); } .split .b { background: var(--accent2); } .split .c { background: var(--muted); }
.split .note { font-weight: 400; font-size: 16px; padding-left: 8px; }

/* stamp */
.stamp { display: inline-block; font-weight: 800; font-size: 24px; padding: 2px 12px; border: 3px solid; border-radius: 8px; transform: rotate(-4deg); }
.stamp.no { color: var(--bad); } .stamp.yes { color: var(--accent); }

/* chain of pills; state chain */
.chain { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; font-size: 20px; }
.chain span { background: var(--accent); color: #fff; border-radius: 20px; padding: 5px 13px; font-weight: 600; }
.chain span.alt { background: var(--accent2); }
.chain span.grey { background: var(--muted); }
.chain span.ghost { background: #fff; color: var(--muted); border: 2px dashed var(--muted); }
.chain i { color: var(--accent2); font-style: normal; font-weight: 800; }

/* ladder */
.ladder { display: flex; flex-direction: column; gap: 6px; }
.ladder div { border-radius: 8px; padding: 5px 14px; font-size: 20px; font-weight: 700; color: #fff; }

/* three-card flow */
.flow3 { display: grid; grid-template-columns: 1fr auto 1fr auto 1fr; gap: 14px; align-items: stretch; margin: 26px 0; }
.flow3 > i { align-self: center; color: var(--accent2); font-style: normal; font-weight: 800; font-size: 40px; }
.flow3 .card { text-align: center; display: flex; flex-direction: column; justify-content: center; }

/* cropped screenshot */
.shot { overflow: hidden; border-radius: 10px; border: 1px solid #DDD; box-shadow: 0 4px 14px rgba(0,0,0,.12); }
.shot img { display: block; max-width: none; }
p.caption { font-size: 16px; color: var(--muted); margin: 6px 0 0; }

/* numbered takeaways */
ol.takeaways { list-style: none; padding: 0; counter-reset: t; }
ol.takeaways li { counter-increment: t; display: flex; align-items: center; gap: 22px; font-size: 36px; font-weight: 700; margin: 22px 0; }
ol.takeaways li::before { content: counter(t); flex: none; width: 62px; height: 62px; border-radius: 50%;
  background: var(--accent2); color: #fff; display: flex; align-items: center; justify-content: center; font-size: 32px; }
ol.takeaways li span { display: block; font-size: 22px; font-weight: 400; color: var(--muted); }
```

## Component snippets

```html
<!-- big number -->
<div class="big">36 %</div>

**give up** or **go elsewhere**
<span class="small">— the shop never knows</span>

<!-- stacked numbers -->
<div class="num">16</div><span class="lbl">shops · self-service · 24/7</span>

<!-- proportional bar: widths are the real shares -->
<div class="split"><div class="a" style="width:78%">Producer 78 %<span class="note">(retail ≈ 50 %)</span></div><div class="b" style="width:12%">Shop 12 %</div><div class="c" style="width:10%">Us 10 %</div></div>

<!-- stamp -->
Accept · Conditional → <span class="stamp no">REJECTED</span>

<!-- chain, with a legend when colour means owner -->
<div class="chain"><span class="alt">Train</span><i>→</i><span>Deploy</span></div>
<p class="small">orange: Team A · green: Team B</p>

<!-- state chain -->
<div class="chain"><span class="grey">Baseline ✓</span><i>→</i><span>Models</span><i>→</i><span class="ghost">Pilot</span></div>

<!-- ladder: best first, decreasing width -->
<div class="ladder">
<div style="background:#208E18; width:100%">Best source</div>
<div style="background:#F69100; width:80%">Fallback</div>
<div style="background:#5B6770; width:60%">Nothing, still works</div>
</div>

<!-- takeaways -->
<ol class="takeaways">
<li><div>Short line<span>one-line subtitle</span></div></li>
</ol>
```

## Cropped screenshots

Keep the full-resolution capture in `assets/` and crop it in CSS: a fixed-size `.shot` window, the image scaled with `width` and shifted with negative margins.

```html
<div class="shot" style="width:620px; height:400px">
  <img src="assets/app-delivery.png" style="width:1264px; margin:-32px 0 0 -322px">
</div>
<p class="caption">Per article: what to bring · forecast stock · expected sales</p>
```

Tune `width` (zoom) first, then the margins (top, left). Check the result in the rendered slide.

## Icons and mascots

- **Inline SVG icons** inside pills or text, in white or a theme colour, about 20–26 px:
  ```html
  <span><svg width="26" height="18" viewBox="0 0 26 18" style="vertical-align:-2px; margin-right:8px">
  <rect x="1.5" y="1.5" width="23" height="15" rx="2.5" fill="none" stroke="#fff" stroke-width="2.5"/>
  <path d="M 2.5 3 L 13 10 L 23.5 3" fill="none" stroke="#fff" stroke-width="2.5"/></svg>Delivery list</span>
  ```
- **Mascots** are SVG files placed absolutely in a free corner, with an optional caption:
  ```html
  <div style="position:absolute; right:80px; bottom:48px; width:240px; text-align:center">
  <img src="assets/mascot.svg" width="120">
  <div class="small">Wednesdays: sausages</div>
  </div>
  ```
- **Visible updates**: `<s>Jun 2027</s> <b style="color:var(--accent2)">Dec 2027</b>`.

## Repository hygiene

- Keep sources (draw.io files, original screenshots) out of the deck's `assets/`, or git-ignore them.
- Document the export commands and flags in the README.
