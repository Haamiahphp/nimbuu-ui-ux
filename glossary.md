# Glossary

Source keys: **RUI** = Refactoring UI · **PUI** = Practical UI · **CT** = Creative Tim.

---

**80/20 Rule (Pareto Principle)** (PUI) · ~80% of effects come from ~20% of causes. ~80% of
users use 20% of features; ~80% of attention goes to 20% of a page. Optimise the common path,
not edge cases. → `ch01`

**Accent colours** (RUI) · Colours beyond greys and the primary, used to communicate specific
things: a new feature, a destructive confirmation, a warning, a positive trend, or to
distinguish categories in charts and tags. → `ch05`

**Ambiguous spacing** (RUI) · When the space inside a group equals or exceeds the space
around it, so membership is unclear. A bug, not a style. → `ch04`

**Analogous palette** (CT) · Three colours side by side on the wheel; pick one dominant, use
the others as accents. → `ch05`

**APCA (Accessible Perceptual Contrast Algorithm)** (PUI) · The WCAG 3 draft contrast method.
Numbers instead of ratios, dependent on size and weight, and directional. Fixes cases where
WCAG 2 gives the wrong answer, particularly on dark backgrounds. → `ch05`, `cheatsheet.md`

**Baseline** (RUI, PUI, CT) · The imaginary line letters rest on. Align mixed font sizes on
one line to the baseline, not the vertical centre. → `ch04`, `ch06`

**Box model** (PUI) · Margin (space to neighbours), border (the edge stroke), padding (space
between border and content). → `ch04`

**Breadcrumbs** (CT) · Navigation showing page hierarchy. Necessary for small sites with more
than two pages; links must be highlighted enough to convey the hierarchy. → `ch12`

**Cognitive load** (PUI) · The brain power required to operate an interface, as opposed to
doing the task. Reduce by removing styles and information, grouping, using familiar patterns,
staying consistent, and creating a clear hierarchy. → `ch01`

**Common region** (PUI, Gestalt) · Items inside the same boundary read as a group. The
strongest grouping cue, and the heaviest. → `ch04`

**Complementary palette** (CT) · Two colours on opposite sides of the wheel. High contrast,
high impact. → `ch05`

**Continuity** (PUI, Gestalt) · Elements arranged in a continuous line read as related. Break
the line to end a group. → `ch04`

**CUBI Experience Model** (CT, Corey Stern) · Content, User goals, Business goals,
Interactions. Names content as a main component of user experience. → `ch12`

**Decorative border** (PUI) · A border whose only job is emphasising separation. Removing it
would not hurt usability, so it has no contrast minimum. Contrast with **non-decorative
border**. → `ch05`, `ch08`

**Disabled button** (PUI) · A button that cannot be actioned. Avoid: it strands people
without explaining why, fails contrast, and is not keyboard focusable. → `ch09`

**Display typeface** (PUI) · Decorative, designed for large sizes only, strong character. Not
suitable small. → `ch06`

**Elevation** (RUI, PUI) · Position on the virtual z-axis, expressed with shadows. Higher
elevation reads as closer and more prominent. → `ch07`

**Fitts's Law** (PUI) · The closer and larger a target, the faster it is to select. Keep
actions next to what they act on; minimum 48pt × 48pt. → `ch01`, `ch04`

**Flat design** (CT, RUI) · Design without shadows, gradients, or light-mimicking effects.
The effective versions still convey depth, using colour and solid shadows. → `ch07`

**Fluid grid** (CT) · Column width changes with screen width while margin and gutter widths
stay fixed. The recommended type for responsive interfaces. Contrast with **fixed grid**,
where columns and gutters are fixed and margins flex, suited to forms and articles. → `ch04`

**Font vs. typeface** (PUI, CT) · A typeface is a set of related fonts sharing a style
(Helvetica). A font is a specific variation within it (Helvetica Bold). → `ch06`

**Friction** (PUI) · Deliberately raising interaction cost so an action is harder to take by
accident. Scaled to the severity of potential data loss: initial, light, medium, heavy. → `ch09`

**Front-loading** (PUI) · Putting the important information at the start of headings, lists,
and links, because people scan left to right. → `ch10`

**Glassmorphism** (CT) · Light or dark objects over colourful backgrounds with a background
blur, giving a frosted-glass look. Named as a 2021 trend by CT; named by PUI as a style where
clear hierarchy and sufficient contrast are very hard to achieve. → `SKILL.md` conflicts

**Goal-Gradient Effect** (PUI) · Motivation increases as the goal gets closer. Show progress
in multi-step forms. → `ch01`, `ch08`

**Golden Ratio (1.618)** (CT, PUI) · A type scale ratio. Listed by both; too coarse for
interface work. → `ch06`

**Gutter** (PUI, CT) · The empty space separating grid columns. Fixed width, narrower than a
column, never holds content. → `ch04`

**Halation** (CT) · White letters bleeding into a pure black background, blurring the text.
Especially affects people with astigmatism. Reason to avoid pure black backgrounds. → `ch05`

**Hick's Law** (PUI) · Decision time increases with the number and complexity of choices.
Remove, group, step, or recommend choices. → `ch01`, `ch02`

**HSB (Hue, Saturation, Brightness)** (PUI, CT) · The design-tool colour space. 0% brightness
is always black; 100% brightness is only white when saturation is 0. **Not the same as HSL.**
→ `ch05`

**HSL (Hue, Saturation, Lightness)** (RUI, CT) · The web colour space. 0% lightness is black,
100% is white, 50% is the pure hue. Preferable to hex and RGB because it maps to attributes
the eye perceives. → `ch05`

**Hue** (RUI, PUI, CT) · A colour's position on the wheel, in degrees. 0° red, 120° green,
240° blue. Without saturation, hue is irrelevant. → `ch05`

**Interaction cost** (PUI) · The sum of physical and mental effort required to achieve a
task: looking, scrolling, searching, reading, clicking, waiting, typing, thinking,
remembering. Measurable, therefore reducible. → `ch01`

**Inverted pyramid** (PUI) · Writing structure putting the most important information first,
then supporting information, then background detail. → `ch10`

**Jakob's Law** (PUI) · People expect your product to work like the other products they
already use. Stick with conventional patterns; innovate where it differentiates. → `ch01`

**Kerning** (CT) · Adjusting the space between specific letter pairs, most needed when
capitals sit next to each other. → `ch06`

**Line height** (all three) · Vertical distance between lines. Inversely proportional to font
size, proportional to line length. ≥1.5 for long body text. → `ch06`

**Line length** (RUI, PUI) · Characters per line including spaces. 45 to 75 (RUI), 40 to 80
(PUI). Use the overlap. In `em`: 20 to 35. → `ch06`

**Modular scale** (RUI, PUI) · A type scale generated by repeatedly multiplying a base size by
a ratio. Generate with it, round to whole px, hand-tune after. → `ch06`

**Monochromatic palette** (PUI, CT) · Variations of a single colour rather than neutral greys.
The default construction for a new product's UI palette. → `ch05`

**Neumorphism** (CT) · Flat design combined with soft shadows and highlights. Named as a
trend by CT; named by PUI as a style with hierarchy and contrast problems. → `SKILL.md`
conflicts

**Non-decorative border** (PUI) · A border that identifies an interface element, such as a
form field outline. Must reach 3:1. Contrast with **decorative border**. → `ch05`, `ch08`

**Perceived brightness** (RUI) · Every hue has an inherent brightness independent of its HSL
lightness. Three local minimums (red, green, blue), three local maximums (yellow, cyan,
magenta). Rotate hue toward a bright one to lighten without losing intensity. → `ch05`

**Points (pt)** (PUI) · The UI design unit. 1pt = 1px @1x, 4px @2x, 9px @3x. Always design
@1x in points. → `ch04`

**Progressive disclosure** (PUI) · Revealing information gradually, as needed. Slightly raises
interaction cost, significantly lowers cognitive load. → `ch02`

**Proximity** (PUI, Gestalt) · Elements near each other read as related. Group with spacing
before reaching for a container. → `ch04`

**Rule of Thirds** (PUI, CT) · Divide an image into a 3×3 grid; the four intersections are
focal points. Placing the subject on one introduces motion and flow. → `ch04`, `ch11`

**Saturation** (RUI, PUI, CT) · How vivid a colour is. 0% grey, 100% intense. Its effect
weakens as lightness approaches 0% or 100%, so raise saturation for light and dark shades.
→ `ch05`

**Screen magnifier** (PUI) · Software enlarging part of an interface. More widely used than
screen readers. Users see only a small part at a time, which is why right-aligned buttons and
second form columns get missed. → `ch01`

**Screen reader** (PUI) · Software describing an interface by speech or braille. Users often
listen to a list of all headings or all links to navigate, which is why both must make sense
out of context. → `ch01`, `ch10`

**Serial Position Effect** (PUI) · People best remember the first and last items. Put the most
important item first or last. → `ch01`, `ch03`

**Similarity** (PUI, Gestalt) · Things that look alike read as related, and as behaving alike.
Same look must mean same behaviour. → `ch04`

**Squint Test** (PUI) · Squint, blur, zoom out, or step back. If you can still tell what
matters and what the screen is for, the hierarchy works. Also the test for sufficient white
space. → `ch03`, `audit.md`

**Stepper** (PUI) · A numeric control with + and − buttons plus direct typing. Lower
interaction cost than a dropdown for small numeric changes. → `ch08`

**System colours** (PUI, CT) · Red error, amber warning, green success, blue info. Never used
without a second, non-colour cue. → `ch05`

**Tints and shades** (CT) · Tints are made by increasing lightness (adding white); shades by
decreasing it (adding black). → `ch05`

**Toggle switch** (PUI, CT) · A control with two mutual states that takes effect
**immediately**. Contrast with a checkbox, which takes effect on submit. Do not put ON/OFF
text inside the graphic. → `ch08`

**Type scale** (all three) · A limited set of font sizes generated from a base and a ratio,
used consistently across a product. → `ch06`

**Usability risk** (PUI) · The risk that someone has difficulty using an interface. The
primary lens for judging a design decision. → `ch01`

**Usage guidelines** (PUI) · The written rules for how to use a design system's components and
styles. The most commonly omitted part of a design system, and the reason many fail. → `ch02`

**Visual hierarchy** (RUI, PUI) · How important elements appear relative to one another. The
most effective tool for making something feel designed. Built with size, colour, contrast,
spacing, position, and depth. → `ch03`

**WCAG 2.1 level AA** (PUI, RUI) · The accessibility conformance level to treat as the floor.
4.5:1 for small text, 3:1 for large text and non-decorative UI elements. → `ch05`

**White space** (RUI, PUI) · The empty space between and around elements: padding, margins,
space between lines. Not necessarily white. Should be **removed, not added**: start with too
much. → `ch04`

**Wizard** (CT) · A form guiding someone through required steps toward a goal, reducing errors
by enforcing an order. 2 to 10 stages. → `ch08`

**x-height** (RUI, PUI) · The height of lowercase letters in a typeface. Taller x-heights are
more legible at small sizes; avoid condensed faces with short x-heights for UI text. → `ch06`

**Z-pattern / F-pattern** (CT) · The common layout scanning patterns. Place important elements
and buttons where the eye already travels. → `ch09`, `ch12`
