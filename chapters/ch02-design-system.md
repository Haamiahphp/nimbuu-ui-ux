# Ch02: The design system

Source keys: **RUI** = Refactoring UI · **PUI** = Practical UI · **CT** = Creative Tim.

---

## Why constraints, not freedom

Unlimited options sound good and are a paralysing curse in practice (RUI, PUI). Without
constraints, decision-making is torture because there is always more than one right
choice:

- Should this text be 12px or 13px?
- Should this shadow be 10% or 15% opacity?
- Should this avatar be 24px or 25px?
- Should this button be medium or semibold?
- Should this headline have 18px or 20px of bottom margin?

Those are unanswerable because none of the answers is wrong. Pick from a set of 8 to 10
predefined values instead and the question becomes answerable.

**Designing by process of elimination** (RUI): when your scale is constrained, guess the
value you think fits, then try the value on either side. Usually two of the three are
obviously bad, and you are done. If an outer option wins, repeat with that as the new
middle.

## Systematise everything (RUI)

Build a system for anything where you feel yourself labouring over a low-level decision:

font size · font weight · line-height · colour · margin · padding · width · height ·
box shadow · border radius · border width · opacity

You do not need to define all of it up front. What matters is approaching design with a
system-focused mindset: look for chances to introduce a system as you make new decisions,
and **never make the same minor decision twice**.

## PUI's three steps to a design system

### 1. Set predefined style options

A small named set per property, each with a stated purpose.

**Colour.** A palette where each variation has a job. In PUI's system:

| Primary | Darkest | Dark | Medium | Light | Lightest |
|---|---|---|---|---|---|
| Actions | Headings | Secondary text | Dark borders | Light borders | Backgrounds |

That means you stop hunting for a grey for input borders, checkbox borders, and radio
borders: they all take the same one. Full construction in `ch05-colour.md`.

**Typography.** Define sizes and weights once, reuse them. PUI's working set (base 18px,
1.250 Major Third): H1 44 bold, H2 36 bold, H3 28 bold, H4 22 bold, Body 18 regular,
Small 15 regular. Full construction in `ch06-typography.md`.

**Spacing.** T-shirt sizes on an 8pt grid:

| XS | S | M | L | XL | XXL |
|---|---|---|---|---|---|
| 8pt | 16pt | 24pt | 32pt | 48pt | 80pt |

Why 8: many screen sizes divide by 8, and it gives more flexibility than 10. All elements
end up aligned to an 8pt grid. Use 4pt increments only for dense interfaces. Like the type
scale, spacing options should grow faster as they get bigger.

**Everything else.** PUI also predefines 3 shadows (small, medium, large) and 3 border
radii (8pt, 16pt, 32pt for small, medium, large elements).

### 2. Create reusable modules

Modular design: break the interface into small, reusable, replaceable parts.

1. Build the **smallest components first**: buttons, avatars, input fields. These are the
   building blocks.
2. **Compose small into large**: avatar + text → author block → card.
3. **Arrange components into templates**: a list of cards → a landing page.

The goal is a component library / UI kit: one place to view, manage, and reuse everything.
The same button component appears inside a hero, a pricing card, a course card, and a
dialog.

### 3. Define usage guidelines

**Most design systems forget this and it is where they fail.** Tokens and components with
no rules for how to use them will not produce a consistent product across a team.

Usage rules cover visual styles *and* language. PUI's own list:

- Indicate actions using the primary colour
- Use sentence case
- Left-align buttons
- Left-align text
- Try to avoid disabled buttons
- Front-load text
- Be concise, use plain and simple language

Add rules for spacing per level, for example (PUI):

- Medium (24pt) internal padding for components like cards
- Large (32pt) gaps between columns
- Extra extra large (80pt) vertical padding for page sections

## Test the system in context (PUI)

Build one interface example that contains **every** colour variation, every text style,
and several components. Seeing the whole set in context is the only reliable way to know
they work together. PUI uses a share-with-people dialog for this: it has a heading, body
text, an input with a border, a primary button, a small-caps label, list rows with
avatars, and tertiary actions.

## Do not over-build (PUI, RUI)

- **Every element of the system must earn its place.** A text style you do not need is
  noise and complexity.
- Prefer opacity changes for hover states over adding new colour variations.
- Do not add new palette shades casually. If you are not diligent about limiting the
  palette, you may as well have no colour system at all. (RUI)
- Trust your eyes over the numbers. A systematic approach gets you started; expect to
  tweak saturation or lightness on a shade once you see it in use. (RUI)

## Less is more (PUI)

**Remove unnecessary information.** Every element you add competes with the ones already
there. Fast wins: delete repeated elements (a course name repeated in every chapter title
becomes a subheading), cut filler words and introductory phrases, and reveal secondary
information gradually.

**Remove unnecessary styles.** Decorative lines, colours, backgrounds, and animations that
convey nothing still cost attention. PUI's worked example of a team list that goes wrong:
list items given decorative colours that people assume are meaningful; a heading coloured
blue and underlined even though it is not a link; a decorative icon next to the heading
that looks like a button; icons all prominent enough to compete with the names.

**Style trends fade.** The more trendy effects you use, the worse the interface ages.
Glassmorphism and neumorphism specifically make it very hard to create a clear hierarchy
or reach sufficient contrast. Experiment, but not at the cost of excluding people.

**Progressive disclosure.** Show only what is needed for the task at hand; make the rest
easy to reach. It raises interaction cost slightly and lowers cognitive load a lot. Do not
label the reveal "Show more"; use a descriptive label that survives being read out of
context.

**Minimal is not simple.** A minimal interface has fewer elements; that does not make it
understandable. Removing or hiding too much harms usability. PUI's failing example: a
photo editor where the filters and bottom nav are unlabelled, selected states are too
subtle to see, share and save are hidden, and icon contrast is insufficient. Simplify by
making important actions **visible, labelled, and sufficiently contrasted**, not by
deleting them.

**Design for the smallest screen first.** Restricted space forces you to prioritise. Start
on a large screen and you will fill it because the room is there.

**Break up choices** (Hick's Law). Four ways, in order of preference:

1. **Remove** choices. Every option must earn its place.
2. **Group or categorise** them. Choosing between a few categories is faster than scanning
   a long list.
3. **Break into steps.** Long forms into stages; deep navigation into levels.
4. **Recommend** choices. Popular items, suggested search terms.
