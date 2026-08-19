# Ch04: Layout and spacing

Source keys: **RUI** = Refactoring UI · **PUI** = Practical UI · **CT** = Creative Tim.

---

## Grouping: the four methods (PUI, Gestalt)

Breaking information into groups of related elements structures the interface and makes it
faster to understand and remember. Four methods, combinable:

### 1. Common region: put related things in the same container

Items inside the same boundary read as a group. Containers are made with borders, shadows,
or background colours. **This is the strongest grouping cue**, which is why it is used for
the main structure of an interface: a dark background containing the sidebar, a light
background plus shadow containing the player controls, a border containing the account
menu.

Containers **overpower spacing**. PUI's worked example: in a blog grid where descriptions
have uneven lengths, the author block ends up closer to the *next* article than its own.
Spacing cannot fix that reliably; a container can.

**But do not containerise every group.** It clutters. Look for chances to use the other
three methods first, because they are subtler and produce a simpler design.

### 2. Proximity: place related elements close together

Elements near each other read as related. Separate unrelated elements with more space.
Grouping with spacing rather than containers declutters an interface.

PUI's worked example: a landing page with three feature blocks in bordered cards. Remove
the borders and the groups survive, because the spacing already separates them and
similarity plus continuity reinforce it. The design gets simpler for free.

### 3. Similarity: make related elements look alike

Alike things get grouped by the mind. Give related elements similar size, shape, and
colour.

**Within a group, break similarity to highlight one item.** Pricing cards that look alike
read as a set; the middle one stands out because it is larger, has a different border
colour, a filled button, and a "most popular" badge.

**Similar-looking must mean similar-functioning.** If elements look alike, people expect
them to behave alike. Two failures from PUI:

- Icon buttons styled like the secondary button (blue text, border) look interactive when
  they are not. Fix: remove the blue and the border.
- "Verified" badges styled like the primary button look tappable. Fix: green instead of the
  blue action colour (it means success, not action), a more rounded badge shape, and a
  lighter background so the primary button stays the most prominent thing.

### 4. Continuity: align related elements in a line

Elements arranged on a continuous straight or curved line read as related, and the eye
follows the line. Lists are the everyday case. **Break the line** to end a group or
highlight something (an inline subscribe block interrupting an article list).

## Ambiguous spacing is a bug (RUI)

When groups are separated by a border or background, membership is obvious. Without a
separator, it is not.

The failure mode: a stacked form where the gap below the label equals the gap below the
input. The label does not feel attached to its field. At best people work harder; at worst
they type data into the wrong field.

The fix is always the same: **increase the space between groups so there is more space
around a group than within it.**

Same bug shows up in:

- Articles, when section headings do not have enough space above them
- Bulleted lists, when the gap between bullets equals the line-height of a single bullet
- Horizontally laid out components, not just vertical ones

**Rule: whenever you rely on spacing to connect a group, always ensure there is more space
around the group than inside it.**

## The spacing scale

**A linear scale does not work** (RUI). "Everything is a multiple of 4px" does not help you
choose between 120 and 125. A useful system accounts for the *relative* difference between
adjacent values. At the small end, a couple of pixels matter a lot (12 → 16px is +33%). At
the large end they are imperceptible (500 → 520px is +4%, eight times less significant).

**Rule (RUI): no two values in your scale should ever be closer than about 25%.**

**Build it (RUI):** start from a sensible base, 16px is ideal because it divides nicely and
is the browser default font size, then build with factors and multiples. Values start
packed at the small end and spread further apart as they grow.

**PUI's scale**, which satisfies RUI's 25% rule at every step:

| XS | S | M | L | XL | XXL |
|---|---|---|---|---|---|
| 8pt | 16pt | 24pt | 32pt | 48pt | 80pt |

Why 8: many screen sizes divide by 8, and it gives more flexibility than 10. Use 4pt
increments for dense interfaces that need more control.

## Applying the scale: space by relatedness (PUI)

**How much space depends on how closely related the elements are.**

```
XS      S       M       L       XL      XXL
8pt    16pt    24pt    32pt    48pt    80pt
closely related  ──────────────────►  not related
```

Interfaces are rectangles inside rectangles. **Start with the smallest spacing on the
innermost rectangles and increase as you move outward.**

PUI's worked example, a landing page:

| Level | Value | What |
|---|---|---|
| Innermost | XS 8pt | inside card text: heading to its own description |
| Next out | M 24pt | top section content, card internal padding |
| Next out | L 32pt | gaps between nav links, gaps between cards (the 12-column gutter) |
| Outermost | XXL 80pt | vertical padding between page sections |

Applying the same value (say 16pt) everywhere, regardless of relatedness, produces the
cluttered, squashed, hard-to-parse version. That single change is the difference.

Write the rules down (PUI): "medium 24pt internal padding for cards", "large 32pt between
columns", "XXL 80pt vertical padding for sections".

## Be generous with white space (RUI, PUI)

**White space should be removed, not added** (RUI). The normal workflow adds margin until
things stop looking actively bad, which means every element gets the minimum breathing room
that avoids ugliness. To look *great* you usually need more. Start by giving something way
too much space, then remove until you are happy. What feels like "a little too much" on an
isolated element usually turns out to be "just enough" in a full UI.

PUI's version of the same advice: instead of the XS 8pt option, consider the next one up.

White space is not necessarily white; it can be a colour, pattern, or image. It is padding,
margins, and the space between lines of text. **It is a design element, not leftover
space.**

**Dense UIs have their place** (RUI). A dashboard that needs a lot of information visible at
once is worth making busier. The point is that density should be a **deliberate decision**,
not the default. It is far more obvious when you need to remove white space than when you
need to add it.

**Use the Squint Test** to check: blur the interface, and if you cannot distinguish
elements, increase spacing. (PUI)

## You do not have to fill the whole screen (RUI)

Just because your canvas is 1400px does not mean you should use it. If you need 600px, use
600px. Spreading things out makes an interface harder to interpret; extra space around the
edges never hurt anyone. This applies to sections too: nothing must be full-width just
because the navigation is.

**Shrink the canvas.** Designing something small on a huge canvas is hard. Start at ~400px
and design mobile first, then take it to a large screen and fix whatever felt like a
compromise. You will change less than you expect.

**Think in columns.** Something that works best narrow but feels unbalanced inside a wide
UI: split it into columns instead of stretching it. A narrow form with its supporting text
moved to a second column feels balanced without compromising the form's optimal width.

**Do not force it either way.** If you need a lot of space, take it.

## Grids

**PUI + CT: align the main layout to a 12-column grid.**

- **Columns**: flexible, percentage-based, so they adapt to screen size. 12 on desktop,
  fewer on tablet, 4 on mobile. Three cards spanning 4 columns each on desktop stack on
  mobile.
- **Gutters**: the empty space between columns. Fixed width, narrower than columns, never
  used to hold content. 32pt desktop, 16pt mobile.
- **Margins**: the space outside the columns, keeping content off the screen edges. Fixed
  or flexible, wider on larger screens. 80pt desktop, 16pt mobile. (CT suggests 160 to
  180pt for very wide layouts and 12/14/16pt gutters; treat that as an alternative, and
  keep gutters on your spacing scale.)
- **Why 12**: most flexible without being complex, and it matches front-end frameworks.
  Never use 7, 9, or 11, which are divisible only by themselves. (CT)
- **Smaller elements inside layout containers do not need to sit on the 12 columns.** Use
  the spacing scale for those. (PUI)

**RUI's counterweight: grids are overrated.** A grid system is fundamentally about giving
elements fluid percentage widths from a constrained set. Treating that as religion breaks
in two common cases:

1. **Fixed-purpose elements should not be fluid.** A sidebar at 3 columns (25%) grows on
   wide screens, wasting space the content could use, and shrinks below its minimum on
   narrow ones, causing awkward wrapping. Give it a **fixed width optimised for its
   contents** and let the main area flex to fill the rest, using its own internal grid.
   The same applies inside components: do not use a percentage unless you actually want
   the thing to scale.

2. **Do not shrink an element until you have to.** A login card at 6 columns (50%) with a
   3-column offset, bumped to 8 columns on medium screens, ends up **wider on medium
   screens than on large ones**, because column widths are fluid. If 500px is the optimal
   card width, give it `max-width: 500px` and only let it shrink when the viewport is
   narrower than that.

**Reconciliation: 12 columns for the page-level layout, fixed or `max-width` for components
with an optimal size.**

## Relative sizing does not scale (RUI)

It is tempting to encode relationships: body 18px and headline 45px becomes `2.5em`. There
is nothing wrong with `em` as a unit, but the relationship it encodes does not survive
context changes.

Drop body copy to 14px on mobile to control line length, and `2.5em` renders at 35px, far
too big for a small screen. A good mobile headline is 20 to 24px, which is 1.5 to 1.7×
body. That is a different relationship, which means there was never a real relationship.

**General rule: elements that are large on large screens need to shrink faster than
elements that are already small.** The gap between small and large should be less extreme
on small screens.

**This also applies within a component.** A button at 16px font with 16px horizontal and
12px vertical padding: defining padding in `em` scales it proportionally, and you get
something that looks zoomed rather than genuinely larger or smaller. Give the large button
*more generous* padding and the small one *disproportionately tighter* padding, and it
actually feels like a large or small button.

**Let go of proportional scaling.** Fine-tuning independently is easier, not harder.

## Alignment

**Align text to improve readability** (PUI). Left-aligned text is easiest to read: every
line starts at the same left edge, giving the eye a consistent anchor. **Maintain a
straight left edge** when combining text with other elements such as icons. An icon that
pushes the heading right while the body text starts further left breaks the edge, and you
can feel the eye working harder.

Centring works in moderation for short blocks. Long body text centred forces the eye to
hunt for each line's starting point.

**Align mixed sizes to the baseline, not the vertical centre** (RUI, PUI, CT). The baseline
is the imaginary line letters rest on. When a large title and a small action sit on one
line, centring offsets their baselines and reads as slightly wrong; baseline alignment uses
a reference the eye already perceives. `$10 /month` with the `/month` vertically centred
looks like it is floating; baseline-aligned it connects to the price.

**Right-align numbers in tables** (RUI, PUI, CT). Keeping the decimal in the same place is
the only way to compare numbers at a glance. Centre-align icons and badges in tables, since
they are roughly the same size (CT).

**Avoid multiple alignments** (PUI). Every additional alignment (left, right, centre) makes
the interface look more complex and messy, and the eye zig-zags. This is worst inside a
small component. PUI's testimonial example: name and role centred, photo right-aligned,
quote left-aligned, stars centred. Aligning almost everything left is simpler and neater; a
right-aligned photo is acceptable because the *majority* share one alignment.

**Hyphenate justified text** (RUI). Justification without hyphenation creates ugly gaps
between words. It works when mimicking a print look, an online magazine or newspaper. But
see the conflict note in `SKILL.md`: **PUI says never justify long body text**, because the
uneven word spacing creates rivers and hurts dyslexic and cognitively impaired readers.
Follow PUI.

## Keep related actions close (PUI, Fitts's Law)

The closer and larger a target, the faster it is to select. Keep actions next to the thing
they act on, with a target area of at least 48pt × 48pt.

PUI's worked example, a slide-out category menu opened by a top-left menu icon:

- The category list sits in the middle of the screen, far from where the finger just was.
- The close button is far from the initial tap position too.
- Menu items are small with a small tap area, so taps must be precise.

The redesign: move the close button to the **start position**, so the finger does not
travel to open and close; move the menu to the top, left-align the text, and increase item
size; add a border around each item to show the large target area, so people do not aim
precisely. Each saving is small; repeated interactions compound them.

## Make sure important content is visible (PUI)

People do not use what they cannot see. Hiding things behind menus keeps an interface
clean and risks people missing them. If there is space, keep important content and actions
visible when needed.

If you must hide things: **make them discoverable.** Expose the edge of off-screen cards so
people know to scroll.

## Ensure the interface is unbreakable (PUI)

Do not design only for short strings and small numbers. Accommodate long data and edge
cases. Prefer reflow or smaller font sizes over hiding overflow, because hidden overflow
may be essential information.

If you must truncate: **crop in the middle, not at the end**, so items stay
distinguishable. `User Interface De...- Chapter 1 - Colours` is usable;
`User Interface Design Fundamentals C...` three times over is not.

## Understand the box model (PUI)

- **Margin**: space between the box and its neighbours
- **Border**: the stroke at the edge of the box
- **Padding**: space between the border and the contents

Interfaces are rectangles inside rectangles, with spacing growing as you move outward.

## Design @1x using points (PUI)

At 72ppi, 1pt = 1px. On modern screens 1pt = 4px (2×2) at @2x, 9px (3×3) at @3x. **Always
work in points, @1x.** Most design tools default to this.

## Rule of Thirds for photos (PUI, CT)

Divide the photo into a 3×3 grid. The four line intersections are focal points the eye
gravitates toward. Align the main subject to one of them, and align horizons and landscape
lines to the horizontal grid lines.

Centring the subject produces a symmetrical image that reads rigid and still. Moving it to
a focal point introduces asymmetry, and with it motion and flow. It is especially effective
on action shots, where it amplifies motion already present.
