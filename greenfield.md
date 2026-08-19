# Greenfield: building a design system from zero

**Use this when a project has no design system, no design tokens, and no brand kit.**

Source keys: **RUI** = Refactoring UI · **PUI** = Practical UI · **CT** = Creative Tim.

The order matters. Each step depends on the ones before it. Do not skip to colour.

---

## Step 0. Before you open a design tool

**Pick a real feature, not the shell.** (RUI) Do not start with the navbar, the sidebar, or
the container width. You do not have the information to decide those yet. An app is a
collection of features; design one real piece of functionality with real content, and the
layout falls out of it.

**Decide the product's density.** This is the one decision that changes several later values:

| Product type | Type scale ratio | Spacing | Palette |
|---|---|---|---|
| Marketing site, landing page | 1.333 to 1.500 | full 8pt scale, generous | PUI 5 variations |
| Product app | 1.200 to 1.250 | full 8pt scale | PUI 5 variations |
| Dashboard, dense tool | 1.125 to 1.200 | 4pt increments available | RUI 9-step ramps if many states |

**Decide the personality** (RUI), which is set by four concrete factors: font choice, colour,
border radius, and language. If you have no gut feeling, look at other sites the target
audience already uses. Do not borrow from direct competitors.

## Step 1. Spacing scale

**Do this first.** It is the cheapest to change now and the most expensive to change later.

```
XS      S       M       L       XL      XXL
8pt    16pt    24pt    32pt    48pt    80pt
```

Why 8: many screen sizes divide by 8, and it gives more flexibility than 10. (PUI)
Why these values: no two adjacent values are closer than ~25%, which is RUI's rule for a
scale that actually makes decisions easy.

Add 4pt increments only if the product is dense enough to need them.

**Write the application rules down now**, because this is what makes the scale useful:

| Level | Value |
|---|---|
| Innermost text (heading to its own subtext) | XS 8pt |
| Label to its input | 4 to 8pt |
| Between form groups | 24 to 32pt |
| Card internal padding | M 24pt |
| Between columns / grid gutter, desktop | L 32pt |
| Grid gutter, mobile | S 16pt |
| Page section vertical padding | XXL 80pt |
| Between adjacent buttons | S 16pt |

**The rule that generates the rest**: spacing is a function of relatedness. Smallest values
on the innermost rectangles, growing as you move outward. **Spacing inside a group must
always be smaller than spacing around it.** (PUI + RUI)

## Step 2. Type scale

**Base size**: 16 or 18px for body. **18px if the product has long body copy**, which is
PUI's floor for readability.

**Generate with a ratio, round to whole px, then hand-tune.** (PUI generates, RUI hand-tunes;
both are right about different halves.)

Worked example, base 18px at 1.250 Major Third (PUI):

| Style | Size | Weight | Line-height |
|---|---|---|---|
| Heading 1 | 44px | Bold | 1.1 |
| Heading 2 | 36px | Bold | 1.2 |
| Heading 3 | 28px | Bold | 1.3 |
| Heading 4 | 22px | Bold | 1.4 |
| Body | 18px | Regular | 1.6 |
| Small | 15px | Regular | 1.5 |

**Two weights only**: regular (400/500) and bold (600/700). Nothing under 400 for UI text.
(RUI + PUI)

**Typeface**: one neutral sans serif. Filter font directories to 10+ styles, sort by
popularity, prefer taller x-height and wider default letter-spacing. When in doubt use the
system stack:
`-apple-system, Segoe UI, Roboto, Noto Sans, Ubuntu, Cantarell, Helvetica Neue`.
A second typeface, for headings only, comes later when you want personality. (RUI + PUI)

**Units: px or rem, never em** for the scale itself. Nested `em` computes off-scale. (RUI)

**Line length: 45 to 75 characters** (20 to 35em). Constrain the paragraph even when the
content area must be wider for images or other components.

**Do not create text styles you will not use.** (PUI)

## Step 3. Design it in grayscale, at mobile width

Before colour exists. (RUI + PUI)

- ~400px canvas
- Greys only
- Spacing, size, and contrast carry the whole hierarchy

This forces the hierarchy to be real. When you add colour later, it enhances a structure that
already works instead of hiding one that does not.

Then take it to a large screen and fix only what felt like a compromise. You will change less
than you expect.

## Step 4. Colour palette

**Two valid constructions. Pick by product complexity.**

### Option A: PUI's five variations (default for a new product)

One brand colour plus five variations, each with a stated job and a stated contrast
requirement. Fewest decisions, accessibility rules built in.

**Light palette** (worked example, hue 230):

| Role | HSB | Used for | Requirement |
|---|---|---|---|
| Primary | 230, 70, 80 | actions: links, buttons | ≥4.5:1 vs. lightest |
| Darkest | 230, 60, 20 | headings, body, labels | ≥4.5:1 vs. lightest |
| Dark | 230, 30, 45 | secondary text | ≥4.5:1 vs. lightest |
| Medium | 230, 20, 66 | non-decorative borders (form fields) | ≥3:1 vs. lightest |
| Light | 230, 10, 95 | decorative borders | decorative |
| Lightest | 230, 2, 98 | alternate backgrounds | must let the above pass |
| White | 0, 0, 100 | main background | must let the above pass |

**Construction**: start from the brand hue. Greatly decrease brightness for **darkest** (and
saturate it heavily, because it is so dark). Then repeatedly increase brightness and decrease
saturation to walk up through dark, medium, light, lightest. Each is a grey with a tinge of
the brand hue. For a neutral palette, set saturation to 0.

**Dark palette** (worked example, hue 166): Primary 166,50,90 (actions) · White (heading
text) · Lightest 166,4,80 (secondary text) · Light 166,6,65 (non-decorative borders) ·
Medium 166,8,33 (decorative borders) · Dark 166,10,23 (alternate backgrounds) ·
Darkest 166,12,15 (main background).

### Option B: RUI's nine-step ramps (complex products)

8 to 10 greys, 5 to 10 shades per colour, up to ten colours for a dense UI with many semantic
states or data visualisation.

**Construction**: pick the base 500 (must work as a button fill), then 900 (darkest text),
then 100 (lightest tint background). Fill 700 and 300 as the perfect compromise between their
neighbours, then 800/600/400/200 the same way. Greys start at a very dark grey, never `#000`.

### Rules that apply to both

- **Design in HSB, ship HSL.** They are not the same: in HSB, 100% brightness is only white
  when saturation is 0
- **Never pure black.** Very dark grey, both for text on white and for a dark background
- **Raise saturation as lightness moves away from 50%**, or light and dark shades wash out
- **Rotate hue to change brightness** without losing intensity: toward 60/180/300° to lighten,
  toward 0/120/240° to darken, never more than 20 to 30°
- **Greys carry temperature**: blue for cool, yellow/orange for warm, or the brand hue for
  monochromatic
- **The brand colour marks interactivity, and only interactivity.** Never on a
  non-interactive element, or headings read as links
- **Never generate shades on the fly** with `lighten()` / `darken()`
- **System colours**: red error, amber warning, green success, blue info. If the brand colour
  is one of these, use the darkest variation (or blue) for actions instead

### If the brand colour will not reach 4.5:1

**Too light** (yellow, for example): use the darkest variation for button text and links, add
a border to buttons so the shape reaches 3:1, or use the light brand colour in a dark
interface instead.

**Too dark**: use white for button text and links, add a border in the light variation so the
button shape reaches 3:1.

## Step 5. Elevation and radius

**Three shadows**: small, medium, large. Define the smallest and largest, fill the middle
linearly.

| Elevation | Use |
|---|---|
| Small, tight blur, sharp edges | buttons, barely lifted cards |
| Medium | dropdowns, popovers |
| Large, high blur | modals, dialogs |

- **Shadow colour is the darkest palette variation, never black.** (PUI)
- **Light comes from above.** Never offset upward
- **Two-part shadows** for realism (RUI): one large soft (direct light) plus one tight dark
  (ambient occlusion). The tight one gets more subtle as elevation rises
- **Dark mode**: never a white shadow; use a darker shade of the element's colour (CT)

**Three radii**: 8pt / 16pt / 32pt for small / medium / large elements. (PUI) Stay consistent;
mixing square and rounded corners almost always looks worse than committing. (RUI) An image
inside a card gets a smaller radius than the card. (CT)

## Step 6. Grid

| Property | Desktop | Mobile |
|---|---|---|
| Columns | 12 | 4 |
| Gutter | 32pt | 16pt |
| Outer margin | 80pt | 16pt |

- Columns are percentage-based and fluid; gutters and margins are fixed
- Elements **inside** a layout container do not need to sit on the 12 columns; use the spacing
  scale for those
- **Components with an optimal size do not go on the grid.** A sidebar or a login card gets a
  fixed width or a `max-width`, and only shrinks when the viewport forces it. This is RUI's
  correction to grid dogma, and it is right

Design **@1x in points**. (PUI)

## Step 7. Build components smallest first

1. **Atoms**: button (3 weights), input, checkbox, radio, avatar, badge, icon
2. **Molecules**: form group, card, list row, nav item
3. **Templates**: page layouts composed of the above

**The button set, which is the highest-leverage component:**

| Weight | Style |
|---|---|
| Primary | Solid fill of the primary colour, white text, rounded corners |
| Secondary | Unfilled, border and text in the action colour |
| Tertiary | Clear, underlined text in the action colour |

Constraints: shape contrast ≥3:1, text contrast ≥4.5:1, target ≥48×48pt, ≥16pt between
buttons, hierarchy must not depend on colour alone, and no light grey secondary (it reads as
disabled).

**The form set:** single column, labels above inputs, 4 to 8pt label-to-input, 24 to 32pt
between groups, field borders ≥3:1, field width matched to the expected input, hints above
the field, required and optional both marked.

## Step 8. Test the system in one screen

Build one interface that contains **every** colour variation, **every** text style, and
several components. PUI uses a share-with-people dialog: heading, body text, an input with a
border, a primary button, a small-caps label, list rows with avatars, and tertiary actions.

**Seeing everything in context is the only reliable way to know it works together.** Expect to
tweak a saturation or a lightness. Trust your eyes over the numbers. (RUI)

Then run the **Squint Test**: blur it. Can you still tell what matters, and what the interface
is for?

## Step 9. Write the usage guidelines

**A system without usage rules is a pile of tokens, and it will not survive a second person
touching it.** (PUI)

Minimum set to write down:

- What the brand colour may touch (interactive elements only)
- Which palette variation each role uses (heading text, secondary text, non-decorative
  borders, decorative borders, alternate backgrounds)
- The three button weights and when each is used
- Spacing rules per level (card padding, column gaps, section padding)
- Capitalisation: sentence case
- Alignment: left, for text and buttons
- Disabled buttons: avoid, enable and validate on submit
- Copy rules: front-load, be concise, plain language, descriptive link text

PUI's own list, as a model of the right length:

> Indicate actions using the primary colour · Use sentence case · Left-align buttons ·
> Left-align text · Try to avoid disabled buttons · Front-load text · Be concise and use
> plain and simple language

## Step 10. Only now, polish

Accent borders, decorated backgrounds, supercharged defaults, custom checkboxes, promoted
quote marks. See `chapters/ch13-finishing-touches.md`.

**Polish applied to a broken hierarchy makes things worse.** If the squint test in step 8
failed, go back.

---

## Fast checklist

```
[ ] Feature picked, not a layout
[ ] Density decided (marketing / app / dashboard)
[ ] Spacing scale locked: 8/16/24/32/48/80
[ ] Spacing application rules written down
[ ] Type scale locked: base + ratio, rounded, hand-tuned
[ ] Two weights only, one sans serif
[ ] Designed in grayscale at ~400px first
[ ] Palette built (PUI 5 or RUI 9), contrast verified
[ ] Brand colour marks interactivity and nothing else
[ ] 3 shadows, 3 radii, shadow colour = darkest variation
[ ] Grid: 12/4 columns, gutters and margins from the scale
[ ] Components built smallest first
[ ] One screen containing every token, squint-tested
[ ] Usage guidelines written down
[ ] Polish last
```
