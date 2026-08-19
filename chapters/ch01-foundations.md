# Ch01: Foundations

Source keys: **RUI** = Refactoring UI · **PUI** = Practical UI · **CT** = Creative Tim.

---

## Minimise usability risk (PUI)

Base design decisions on risk: the risk that someone has difficulty using the interface.
Not on what looks trendy.

Worked examples of choices that trade aesthetics for risk:

- Thin, light grey text looks sleek. Risk: many people cannot read it.
- Icons without labels look clean and minimal. Risk: people do not know what they mean.
  The risk is greater for cognitive and vision impairments.
- Coloured heading text looks lively. Risk: it reads as a link.

Usability testing catches the large risks. The small ones slip through, and it depends on
how diverse your test group is. Most of the time you do not know who will use the
product, so cater to as many people as possible: poor eyesight, low computer literacy,
reduced dexterity, reduced cognitive ability.

**If anything is even slightly vague, confusing, or unclear, simplify it before spending
money on testing.**

## Have a logical reason for every design detail (PUI)

UI design is not "making it pretty". Some elements are purely decorative, but in a
well-designed interface every detail has a rationale that improves usability.

Designing with objective logic instead of subjective opinion:

- makes decisions faster,
- lets you defend them in review,
- lets you give constructive feedback ("this label competes with the value" beats
  "I don't like it").

PUI's worked example, the rationale behind a single row of icon + text blocks:

- Icons and text left-aligned to create a neat left edge: readability, aesthetics, lower
  cognitive load.
- Headings and link text descriptive so they are scannable and survive being read out of
  context by a screen reader.
- Secondary text made less prominent by size and contrast: clear hierarchy.
- Secondary text line-height ≥1.5: readability.
- Link text coloured **and** underlined so colour-blind users can distinguish it.
- Spacing inside each block smaller than spacing between blocks: grouping. All spacing
  from the predefined scale.
- Information broken into small groups: comprehension and decision speed.
- Colours from an accessible monochromatic palette with usage rules.

That is nine reasons for something that looks like nothing. This is the standard.

## Minimise interaction cost (PUI)

**Interaction cost** = the sum of physical and mental effort to achieve a task. Looking,
scrolling, searching, reading, clicking, waiting, typing, thinking, remembering.

It is measurable, therefore reducible. Three highest-leverage moves:

1. **Keep related actions close** (Fitts's Law: the closer and larger the target, the
   faster it is to hit). Minimum target 48pt × 48pt.
2. **Reduce distractions.** Animated banners, pop-ups, unnecessary visuals.
3. **Minimise choice** (Hick's Law: decision time grows with the number and complexity of
   choices). You can also highlight a recommended subset.

PUI's worked example: a product page where quantity is a dropdown and "Add to cart" is
across the screen costs 3 clicks + 1 scroll + a long mouse move. Swap the dropdown for a
stepper and move the button next to it: 2 clicks and a tiny mouse move. Left-aligning the
button also stops screen-magnifier users from missing it.

## Minimise cognitive load (PUI)

Brain power spent operating the interface rather than doing the task. Free that up.

Fast wins:

- Remove unnecessary styles, information, and decisions.
- Break information into smaller groups to show relationships and speed decisions.
- Use conventional design patterns people already know.
- Stay consistent: similar things look and work similarly.
- Give the screen a clear visual hierarchy.

Worked example: a long complex form broken into short steps of related questions. People
get overwhelmed by large problems; small ones are easier to solve.

## The named laws

| Law | Statement | What it changes |
|---|---|---|
| **Fitts's Law** | The closer and larger a target, the faster it is to select | Actions live next to what they act on; 48pt minimum |
| **Hick's Law** | Decision time increases with the number and complexity of choices | Remove / group / step / recommend |
| **Jakob's Law** | People expect your product to work like the other products they use | Use conventional patterns; save innovation for your differentiator |
| **Pareto (80/20)** | ~80% of effects come from ~20% of causes | ~80% of users use 20% of features; ~80% of attention goes to 20% of a page. Optimise the common path |
| **Serial Position Effect** | People best remember the first and last items | Put the most important item first or last (PUI puts price last, next to the CTA) |
| **Goal-Gradient Effect** | Motivation increases as the goal gets closer | Show progress in multi-step forms |

## Use common design patterns (PUI, Jakob's Law)

Design patterns are established solutions to recurring problems. Building on existing
mental models means people spend no time learning new ones. It is the cheapest way to cut
usability issues, cognitive load, and interaction cost at once.

Playing it safe sounds boring, but it saves real money on usability testing and frees you
to solve problems that actually differentiate the product. Innovate where it counts.

If your product sits on a platform (iOS, Android), follow that platform's guidelines
unless they test poorly or produce an inaccessible result.

## Be consistent (PUI)

Consistency means similar elements look and work similarly, **both inside your product
and compared with well-established products.**

Inside your product, that requires a design system with guidelines for components,
templates, visual styles, and language. PUI's own working set, as an example of what a
usage-rules list looks like:

- Indicate actions using the primary colour
- Use sentence case
- Left-align buttons
- Left-align text
- Try to avoid disabled buttons
- Front-load text
- Be concise, use plain and simple language

Outside, follow conventions: link text is underlined, checkboxes are small squares with a
tick, inputs are rectangles with a label on top.

## Keep costs in mind (PUI)

Time is money on commercial work. Efficiency levers:

- Use an existing design system or UI kit.
- Outsource time-intensive work: use an existing icon set rather than drawing one.
- Stick with familiar patterns to save on testing.
- Learn how interfaces are built so you design things that are cheap to build.
- Talk to developers early and often. The simple approach is usually cheaper to build
  *and* easier to use.

## Accessibility (PUI)

Accommodate blindness, low vision, colour blindness, motor impairment, cognitive
disability. In some countries it is a legal requirement.

- Meet **WCAG 2.1 level AA** as a minimum.
- Learn how people with different disabilities use digital products, and include them in
  testing.

**Good accessibility = great usability.** It is not a separate concern. Anyone can get a
temporary impairment (an eye injury, an arm in a cast) or a situational one (bright
sunlight on a phone screen). Sufficient contrast, low interaction cost, and low cognitive
load are simply good design.

**Two assistive technologies that change how you design:**

- **Screen readers** describe the interface by speech or braille. Users step through
  elements with the keyboard, or drag a finger across a mobile screen. Much of this
  depends on front-end code, but headings and link text must make sense **out of
  context**, because screen reader users often listen to a list of all headings or all
  links to jump around.
- **Screen magnifiers** enlarge part of the interface. More widely used than screen
  readers, often alongside them. Users see only a small part of the screen at a time.
  This is why right-aligned buttons and second form columns get missed.

## How to start a design (RUI)

**Start with a feature, not a layout.** When you start "designing the app", you start
thinking about the shell: top nav or sidebar, logo placement, container width. You do not
yet have the information to decide any of that. An app is a collection of features. Pick a
real piece of functionality (say, "search for a flight") and design that. The layout falls
out of the features, not the other way around.

**Detail comes later.** In the earliest stage, do not decide typefaces, shadows, or icons.
If you cannot resist, draw on paper with a thick Sharpie: obsessing over detail is
physically impossible with one. Even when moving to higher fidelity, **hold the colour**.
Grayscale forces spacing, contrast, and size to do all the work, and gives you a strong
hierarchy that colour then enhances.

**Do not over-invest.** Sketches and wireframes are disposable. Users cannot do anything
with a static mockup. Explore, decide, throw them away.

**Do not design too much.** You do not need every feature designed before you implement.
Figuring out every edge case in the abstract, with only a design tool and your
imagination, is where frustration lives.

**Work in cycles**: design a simple version of the next feature, build it, hit the
unexpected complexity in something real, fix it there, then go back to design mode.

**Be a pessimist.** Do not imply functionality you are not ready to build. If you design a
comment box with attachments and attachments turn out to be three weeks of work, you ship
nothing, when a comment system without attachments would have been better than no comment
system. Design the smallest useful shippable version. Nice-to-haves get designed later.

## Levelling up (RUI)

Two habits that keep compounding:

1. **Look for decisions you would not have made.** When you like a design, ask: did the
   designer do something here I would never have thought of? An inverted datepicker
   background, a button placed inside a text input, two colours in one headline.
2. **Rebuild your favourite interfaces from scratch, without opening devtools.** Working
   out why yours looks different is how you discover things like "reduce line-height for
   headings", "add letter-spacing to uppercase", "combine multiple shadows".
