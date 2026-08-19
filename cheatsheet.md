# Cheatsheet: every number in one place

Source keys: **RUI** = Refactoring UI · **PUI** = Practical UI · **CT** = Creative Tim.

---

## Contrast (WCAG 2.1 AA)

| Element | Minimum ratio | Source |
|---|---|---|
| Small text, ≤18px | **4.5:1** | PUI, RUI |
| Large text: ≥24px regular, or ≥18px bold | **3:1** | PUI, RUI |
| Non-decorative UI elements: form field borders, checkbox and radio borders, button shape, toggle, stepper, meaningful icons | **3:1** | PUI |
| Two buttons distinguished only by fill colour | **3:1 between them** | PUI |
| Button text on button fill | **4.5:1** | PUI |
| Brand colour against the main background | **4.5:1** (it will carry link and button text) | PUI |
| Purely decorative styles that carry no meaning | no minimum | PUI |

### APCA (WCAG 3 draft, PUI only)

Numbers, not ratios. Higher is better. Depends on size *and* weight, and is
directional: the same pair scores differently as text-on-bg vs. bg-on-text.

| Value | Use |
|---|---|
| **90** | Preferred for body text (≥14px regular) |
| **75** | Minimum for body text (≥18px regular) |
| **60** | Minimum for other text (≥24px regular or ≥16px bold) |
| **45** | Minimum for large text (≥36px regular or ≥24px bold) and UI elements |
| **30** | Absolute minimum: placeholder text, disabled button text |
| **15** | Minimum for non-text elements |

**Rule**: WCAG 2.1 AA for anything commercial. Check APCA as well and prefer passing
both. On dark UI, WCAG 2 is known to pass text that is genuinely hard to read.

---

## Spacing

**Scale (PUI, 8pt grid):**

| XS | S | M | L | XL | XXL |
|---|---|---|---|---|---|
| 8pt | 16pt | 24pt | 32pt | 48pt | 80pt |

- Use 4pt increments only for dense interfaces that need more control. (PUI)
- **RUI's constraint, and this scale satisfies it**: no two adjacent values closer than
  ~25%. (8→16 = 100%, 16→24 = 50%, 24→32 = 33%, 32→48 = 50%, 48→80 = 67%.)
- Base 16px is the recommended starting number: divides well, and it is the browser
  default font size. (RUI)

**Application rule (PUI)**: spacing is a function of relatedness. Smallest values on the
innermost rectangles, growing outward.

| Level | Typical value |
|---|---|
| Inside a text block (heading to its own subtext) | 8pt |
| Between a label and its input | 4 to 8pt |
| Between form groups | 24 to 32pt |
| Card internal padding | 24pt |
| Gaps between columns / grid gutter (desktop) | 32pt |
| Grid gutter (mobile) | 16pt |
| Page section vertical padding | 80pt |
| Page outer margins (desktop) | 80pt |
| Page outer margins (mobile) | 16pt |
| Between adjacent buttons | 16pt |
| Minimum between any two tap targets | 8pt |

**When in doubt, go one step up.** More white space is nearly always the safer error. (PUI)

---

## Type

**Scale ratios (PUI):**

| Ratio | Name | Fits |
|---|---|---|
| 1.067 | Minor Second | very dense |
| 1.125 | Major Second | dashboards, tools |
| 1.200 | Minor Third | apps |
| **1.250** | **Major Third** | **general default** |
| 1.333 | Perfect Fourth | marketing |
| 1.414 | Augmented Fourth | marketing |
| 1.500 | Perfect Fifth | simple marketing pages |
| 1.618 | Golden Ratio | too coarse for UI (CT recommends it; do not) |

Small scale for complex apps and dashboards. Large scale for simple marketing. Consider
dropping to a smaller ratio on mobile so headings stop wrapping. (PUI)

**PUI's worked scale (base 18px, ratio 1.250):**

| Style | Size | Weight |
|---|---|---|
| Heading 1 | 44px | Bold |
| Heading 2 | 36px | Bold |
| Heading 3 | 28px | Bold |
| Heading 4 | 22px | Bold |
| Body | 18px | Regular |
| Small | 15px | Regular |

**Rules:**

| Property | Value | Source |
|---|---|---|
| Long body copy size | **≥18px** | PUI |
| Absolute floor for any text | 12px (avoid) | CT |
| Line-height, long body | **≥1.5**, 1.5 to 2 is the working range | PUI, RUI |
| Line-height, narrow column | 1.5 | RUI |
| Line-height, wide column | up to 2 | RUI |
| Line-height, headings ≥24px | ~1.3, down to 1.1 for very large | CT, PUI |
| Line length | **45 to 75 characters** (PUI says 40 to 80; use the overlap) | RUI, PUI |
| Line length in `em` | 20 to 35em | RUI |
| Font weights in use | **2**: regular 400/500 + bold 600/700 | RUI, PUI |
| Weights below 400 | never for UI text; large headings only | RUI, PUI |
| Units for the scale | **px or rem, never em** (nested `em` computes off-scale) | RUI |
| Letter-spacing, body | leave at 0 | CT, RUI |
| Letter-spacing, large headings | decrease, more as size grows | PUI, RUI |
| Letter-spacing, ALL CAPS labels | increase (~2px at 14px), bold, small | PUI, RUI |
| Max font sizes per section | 3 | CT |

**Choosing a typeface (RUI + PUI):** neutral sans; filter font directories to 10+ styles
(cuts ~85% of Google Fonts); sort by popularity; prefer taller x-height and wider default
letter-spacing for UI text; check multi-language coverage; when unsure use the system
stack: `-apple-system, Segoe UI, Roboto, Noto Sans, Ubuntu, Cantarell, Helvetica Neue`.

---

## Colour

**PUI light palette (5 variations of one hue, worked example hue 230):**

| Role | HSB | Used for | Contrast vs. lightest |
|---|---|---|---|
| Primary | 230, 70, 80 | actions: links, buttons | ≥4.5:1 |
| Darkest | 230, 60, 20 | heading and body text | ≥4.5:1 |
| Dark | 230, 30, 45 | secondary text | ≥4.5:1 |
| Medium | 230, 20, 66 | non-decorative borders (form fields) | ≥3:1 |
| Light | 230, 10, 95 | decorative borders | decorative, no minimum |
| Lightest | 230, 2, 98 | alternate backgrounds | must let the above pass |
| White | 0, 0, 100 | main background | must let the above pass |

**PUI dark palette (worked example hue 166):**

| Role | HSB | Used for |
|---|---|---|
| Primary | 166, 50, 90 | actions |
| White | 0, 0, 100 | heading text |
| Lightest | 166, 4, 80 | secondary text |
| Light | 166, 6, 65 | non-decorative borders |
| Medium | 166, 8, 33 | decorative borders |
| Dark | 166, 10, 23 | alternate backgrounds |
| Darkest | 166, 12, 15 | main background |

**RUI ramp (complex products):** 9 steps per colour, 100 (lightest) to 900 (darkest).
Pick base 500 (must work as a button fill), then 900 (darkest text), then 100 (lightest
tint background), then fill 700 and 300, then 800/600/400/200. Greys: **8 to 10 shades**,
starting at a very dark grey, never `#000`.

**System colours (PUI + CT):** red = error, amber/orange = warning, green = success,
blue = info. If the brand colour is one of these, use the darkest palette variation (or
blue) for interactive elements instead, so meanings do not collide.

**Working rules:**

- HSL for the web (browsers speak it), HSB in design tools. They are **not** the same:
  in HSB 100% brightness is only white when saturation is 0. (RUI, PUI, CT)
- **Raise saturation as lightness moves away from 50%**, or light and dark shades look
  washed out. (RUI)
- **Rotate hue toward the nearest bright hue (60°, 180°, 300°) to lighten**, toward the
  nearest dark hue (0°, 120°, 240°) to darken. Never more than 20 to 30°. (RUI)
- **Greys carry temperature.** Saturate toward blue for cool, yellow/orange for warm, or
  toward the brand hue for a monochromatic palette. Set saturation 0 only if you
  genuinely want neutral. (RUI, PUI, CT)
- **60/30/10** proportion: dominant neutral / secondary / accent. (CT)
- Never `lighten()` / `darken()` on the fly. That is how you get 35 near-identical blues. (RUI)
- Prefer opacity changes over new palette entries for hover states. (PUI)
- Match photo colour temperature to the palette: cool palette, cool photos. Not for
  product photos where true colour matters. (PUI)

---

## Depth

**Shadows:** 3 predefined options, small / medium / large. (PUI, RUI)

| Elevation | Use |
|---|---|
| Small, tight blur | buttons, cards barely lifted |
| Medium | dropdowns, popovers |
| Large, high blur | modals, dialogs |

- **Shadow colour = darkest palette variation, never pure black.** (PUI)
- **Light comes from above.** Never offset a shadow upward. (RUI, PUI, CT)
- **Two-part shadow** (RUI): one large soft shadow with a big vertical offset and blur
  (direct light) plus one tight dark shadow with small offset and blur (ambient
  occlusion). The tight one gets **more subtle as elevation rises**, and is nearly
  invisible at the highest elevation.
- **Raised edge treatment** (RUI): light top border or inset shadow with a slight positive
  vertical offset, plus a small dark shadow below with only a couple of px of blur and
  sharp edges. Hand-pick the light colour; a semi-transparent white sucks out saturation.
- **Inset treatment** (RUI): light bottom border or inset shadow with negative vertical
  offset, plus a small dark inset shadow with positive offset.
- CT's generic "blur >30, opacity <20%" applies to soft elevation shadows only, not to
  the sharp edge-lighting shadows above.
- **Dark mode**: never a white shadow. Use a darker shade of the element's colour. (CT)
- **Colour alone creates depth**: lighter than the background reads raised, darker reads
  inset. Flat designs still convey depth this way, or with a short zero-blur solid
  shadow. (RUI, PUI)

**Border radius (PUI):** 3 options, 8 / 16 / 32pt for small / medium / large elements.
Stay consistent: mixing square and rounded corners in one interface almost always looks
worse than committing to one. (RUI) An image inside a card gets a **smaller** radius than
the card. (CT)

---

## Targets and sizes

| Thing | Value | Source |
|---|---|---|
| Minimum interactive target | **48pt × 48pt** | PUI |
| WCAG minimum | 44pt × 44pt | PUI |
| Material / Apple minimums | 36px / 40px (use 48, it is safer and lands on the 8pt grid) | CT |
| Gap between adjacent targets | ≥8pt | PUI |
| Gap between buttons | 16pt | PUI |
| Small targets | extend the hit area beyond the visible bounds | PUI |
| Icon frame sizes | 16 / 24 / 32px | CT |
| Bottom tab bar items | max 5 | CT |
| Navbar height | ≤80px | CT |
| Wizard steps | 2 to 10; fewer means no wizard, more means restructure | CT |
| Options before switching dropdown to radio buttons | ≤10 → radios | PUI |
| Autocomplete suggestions shown | ~10 or fewer | PUI |
| Header title length | ≤10 words | CT |

---

## Grid

| Property | Desktop | Mobile |
|---|---|---|
| Columns | 12 | 4 |
| Gutter | 32pt | 16pt |
| Outer margin | 80pt (CT: 160 to 180pt for wide layouts) | 16pt |

- 12 columns because it divides into 2, 3, 4, and 6, and matches CSS frameworks. Never 7,
  9, or 11. (PUI, CT)
- Columns are **percentage-based and fluid**; gutters and margins are **fixed**. (PUI, CT)
- Elements *inside* a layout container do not need to sit on the 12 columns. Use the
  spacing scale for those. (PUI)
- **Do not put fixed-purpose components on the grid.** A sidebar or a login card has an
  optimal width; give it that width plus `max-width` and only let it shrink when the
  viewport forces it. (RUI)
- Design **@1x in points**. 1pt = 1px @1x, 4px @2x, 9px @3x. (PUI)

---

## Fast reference: the named laws

| Law | Says | Design consequence |
|---|---|---|
| **Fitts's Law** | Closer and larger targets are faster to hit | Keep actions next to what they act on; big targets |
| **Hick's Law** | Decision time grows with number and complexity of choices | Remove, group, step, or recommend choices |
| **Jakob's Law** | Users expect your product to work like the others they know | Use conventional patterns; innovate only where it is your differentiator |
| **Pareto / 80-20** | ~80% of effects come from ~20% of causes | Optimise the common path, not edge cases |
| **Serial Position Effect** | First and last items are remembered best | Put the most important thing first or last |
| **Goal-Gradient Effect** | Motivation rises near the finish | Show progress on multi-step flows |
| **Common region** (Gestalt) | Same container reads as one group | Strongest grouping signal; also the heaviest |
| **Proximity** (Gestalt) | Close things read as related | Group with spacing before reaching for a border |
| **Similarity** (Gestalt) | Alike things read as related, and as functioning alike | Same look must mean same behaviour |
| **Continuity** (Gestalt) | Things on a line read as related | Lists; break the line to end a group |
