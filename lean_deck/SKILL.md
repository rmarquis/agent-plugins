---
name: lean-deck
description: "Draft or review a presentation deck that is quick to build and quick to present: a promise, one idea per slide, keywords and one visual on the slide, the talk in the speaker notes, and a takeaways close. Inspired by Winston's How to Speak, without the heavy machinery."
---

# Lean Deck

Build a first draft of a presentation deck, or review an existing one, so that it starts from good principles and needs little preparation from the speaker. The principles come from real revisions of a deck; they lean toward Patrick Winston's *How to Speak* (promise, callbacks, takeaways close) but stop well short of applying it mechanically.

The core idea: **the slide is for the audience, the notes are for the speaker.** The slide carries a few words and one visual; the notes carry everything the speaker needs to say, so the speaker can present without rehearsing a script.

## When to use

- The user asks for a deck, slides, or a talk outline (main use: the first draft).
- The user asks to review, lighten, or tighten an existing deck.
- Not for keynote-level polish, where a full *How to Speak* treatment is worth the extra work.

Tool-agnostic. For Marp decks, also read [`references/marp.md`](references/marp.md).

## Workflow: first draft

1. **Brief.** Collect what is missing; ask only for that, in one go:
   - Audience: who they are, what they already know, what they are shy or skeptical about.
   - Length (talk + discussion) and the speaker's role.
   - **The promise:** one sentence: "By the end, you'll know why/how …".
   - **Three things to remember.** They must deliver the promise.
   - Sources (documents, repos, websites, with dates) and the people to credit.
   - Personality: a person to introduce, a running joke, a mascot. Optional.
2. **Outline before slides.** One line per slide: `title · the one idea · the visual · the notes in a phrase`. Roughly one slide per 1–1.5 minutes of talk. Show the outline and let the user reorder, cut, or merge **before** writing any slide.
3. **Draft.** Write the slides by the rules below. Write full speaker notes at the same time; they are not optional.
4. **Check.** Render the deck and look at every slide (overflow, crowding, legibility). Run the checklist at the end of this file.
5. **Iterate in small steps.** After the draft, change one slide (or one rule across slides) at a time. See "Change discipline".

## Workflow: review

1. Read the whole deck and its notes first.
2. Report findings **per slide**, each tied to a rule below, most important first. Keep it short.
3. Propose, don't rewrite: offer the two or three changes with the highest impact; apply them one by one after the user agrees.
4. Never restructure the whole deck in one pass, even if many rules are broken.

## The rules

### 1. Frame: a promise and a callback

- **The promise is the subtitle of the title slide.** It is not a separate slide. Repeat it in the notes of the title slide, followed by the outline in one sentence.
- **Close on "Three things to remember"**, and make it mirror the promise. This slide stays on screen during the whole discussion.
- **No "Thank you" or "Questions?" slide.** Put the discussion prompt (one open question to the audience) and any last stories in the notes of the takeaways slide.
- **Cycle lightly:** the key phrase from the promise comes back in the body (once) and in the takeaways. A recurring visual symbol (e.g. "the red arrow: what we build") is introduced early and pointed at later. Do it implicitly; never label it.

### 2. One idea per slide

- If a slide has two audiences or two messages, split it (e.g. "Plan ahead" for advanced users, "Deliver now" for people in the field).
- If a slide repeats another (a recap, a "the reviewer was right" table), delete it and move its content to the notes of the slide it repeats.
- Cut a slide before shrinking its font.

### 3. Titles

- **Message title when the slide states a general rule** the audience could reuse: "Baseline first", "Degrade, never break", "Data quality and UX first".
- **Plain label otherwise**, 2–4 words: "Meet Sylvain", "Asking the field", "The system", "Where we are".
- No questions, no clickbait ("36 % leave without a word"), no prefix repeating the deck topic ("Acme: …"), no internal codes ("(WP1)", "M3").

### 4. Slide = keywords and one visual; notes = the talk

- Body text: keywords and fragments, roughly 20–30 words per slide at most. No full sentences except a quote.
- Bullets: 3–6 words each; group with a bold lead word ("**Electronics**: doors · fridges · cameras").
- Everything else goes in the notes: explanations, the numbers behind the numbers, sources with dates, caveats, transitions, "If asked about X: …", the punchline of a joke.
- Large type (in a 1280×720 slide, body text ≥ 28–30 px). If it doesn't fit, there is too much on the slide.
- Notes speak about the **content**, never about the technique: no "Slogan:", "Fence:", "Symbol:", "This is the empowerment promise".

### 5. Pick the visual that matches the shape of the content

Replace lists and tables with one of these; reuse the same component across the deck so it reads as one system.

| Content shape | Visual |
|---|---|
| One striking figure | **Big number** + one-line label |
| 2–4 key figures | **Stacked numbers**, each with a small label |
| Shares of a whole | **Proportional bar** with labels in the segments |
| A verdict (accepted/rejected, pass/fail) | **Stamp** |
| A process, a scope list, a priority order | **Chain** of pills with arrows; colour = owner, with a small legend |
| Progress | **State chain**: done ✓ (filled) → in progress (plain) → next (outlined) |
| Fallbacks, a degradation order | **Ladder** of bars with decreasing width |
| Problem → fix → benefit | **Three-card flow** with arrows |
| Two options compared (before/after, A vs B) | **Two cards** side by side, same internal layout |
| Milestones | **Timeline** with a "today" marker |
| A product feature | **Cropped screenshot** + one-line caption saying what to look at |
| Closing | **Numbered takeaways**: a short line + a one-line subtitle |

- Crop screenshots to the part that matters; never show a full-screen capture.
- Icons: small, drawn (SVG), in the deck's colours. No emoji.
- A table is acceptable only for reference data the audience must compare cell by cell; that is rare in a talk.

### 6. Plain words, one example

- Explain jargon on the slide in everyday words: "**Seasonal naive** = 'same as last week'".
- For a general rule with many cases, show one case and label it: "Example: historical weather". The other cases go in the notes.

### 7. Honest claims

- Mark interpretation as interpretation: "Our reading — …" when no official reason was given.
- Name the right actor (who decided, who funded, who built).
- Move contested or easily misread claims off the slide into the notes as "If asked: …".
- Qualify the evidence: "indicative, not statistical"; give the sample size.
- Use current numbers and cite the source and date in the notes; if a figure grew or a date moved, show it openly (~~Jun 2027~~ **Dec 2027**) and say why in the notes.

### 8. Credit people

- List the whole team on the title slide, grouped by organisation, in the order the user chooses.
- Say "our" for team work, "I" only for the speaker's own work.
- Credit partners in diagrams (who owns or built each box).

### 9. Personality, in small doses

- At most one wink per slide and a few per deck: a hand-drawn mascot, a caption, a speech bubble, placed small in a corner.
- The slide shows the setup; the punchline lives in the notes ("Punchline: …").
- The wink never carries information the audience needs.

### 10. Audience-specific lesson slides (optional)

A slide that gives the audience reusable advice (e.g. "Don't be shy about money" for engineers who aren't used to big numbers) works only when it answers a real habit of *this* audience. Add it when the brief points to one; don't add it by default.

## Change discipline

- **Gradual.** Move the deck toward these rules in steps the speaker can absorb. Each change must be small enough that the speaker still owns the slide without preparing again. A large mechanical rewrite will be reverted, however correct each change is.
- **One change, one commit** (if the deck is versioned). Message: `<Slide title>: <what changed>`, e.g. `Plan ahead: 'Forecast → delivery list' chain; drop bottom line`.
- **Don't add machinery:** no section-divider or roadmap slides, no separate promise slide, no "verbal punctuation" slides.
- **State assumptions.** If a fact, number, name order or joke is a guess, say so before using it.

## Speaker notes: what goes in

For every slide, as short lines rather than prose:

- What to say, in the order to say it (2–5 lines).
- The facts behind each number on the slide, with the source and date.
- Caveats and qualifiers removed from the slide.
- `If asked about X: …` for predictable questions.
- The transition to the next slide, if it isn't obvious.
- Jokes: the punchline, plus "keep it light" if needed.

## Checklist

- [ ] The title slide carries the promise as its subtitle and credits the team.
- [ ] Each slide has one idea; there are no recap or duplicate slides.
- [ ] Titles: message titles for general rules only; plain 2–4-word labels otherwise; no questions, prefixes, or codes.
- [ ] Each slide: ≤ ~30 words of body text, one visual, large type, nothing overflowing.
- [ ] Lists and tables replaced by a matching visual; the same components reused across the deck.
- [ ] Jargon explained on the slide; a labelled example instead of every case.
- [ ] Interpretations marked, actors named, contested claims in the notes, numbers sourced and dated.
- [ ] Every slide has notes; the notes hold the talk, not technique labels.
- [ ] At most one wink per slide; punchlines in the notes.
- [ ] The deck ends on the takeaways, which mirror the promise; the discussion prompt is in its notes; there is no "thank you" slide.
