# Ch07: Depth, shadows, and surface

Source keys: **RUI** = Refactoring UI · **PUI** = Practical UI · **CT** = Creative Tim.

---

## Emulate a light source (RUI)

Creating the sense that something is raised or inset requires understanding one rule.

**Light comes from above.** Look at a raised door panel: the top edge is lighter because it
is angled toward the sky and catches more light; the bottom edge is darker because it is
angled away. The only way those edges could be lit that way is if the panel is raised, so
that is how the brain reads it. On an inset cabinet panel it is reversed: a shadow at the
top because the lip above blocks light, and a lighter bottom edge angled upward.

To create depth, decide what **profile** you want the element to have, then mimic how light
would interact with that shape.

### Raised elements

A button with flat top and bottom edges: both edges cannot be visible at once. People look
slightly downward at their screens, so **reveal the top edge and hide the bottom.**

1. The top edge faces up, so make it **slightly lighter** than the button face: a top border
   or an inset box shadow with a slight positive vertical offset.
   **Hand-pick the lighter colour.** A semi-transparent white sucks the saturation out of
   the colour underneath.
2. The raised element blocks light from reaching below it, so add a **small dark box shadow
   with a slight vertical offset**, visible only below.
   **Do not get carried away with blur:** a couple of pixels. These shadows should have
   fairly sharp edges. Look at the shadow cast by a wall outlet or window frame.

### Inset elements

A "well" recessed into the page. Looking slightly downward, only the bottom lip is visible.

1. The bottom lip faces the sky, so give it a **slightly lighter colour**: a bottom border
   or inset shadow with a **negative** vertical offset.
2. The area above blocks light from reaching the top of the well, so add a **small dark
   inset shadow with a slight positive vertical offset**, so it does not poke through at the
   bottom.

Same treatment for text inputs and checkboxes.

**Do not get carried away.** Once you understand the simulation it is tempting to chase
photorealism for hours. In practice that produces busy, unclear interfaces. Borrow visual
cues from the real world; do not try to reproduce it.

## Shadows convey elevation (RUI, PUI, CT)

Shadows are not decoration. They position elements on a virtual z-axis.

**Small shadow with a tight blur** = slightly raised. **Large shadow with a high blur** =
much closer to the user. **The closer something feels, the more it attracts focus.**

| Elevation | Typical use |
|---|---|
| Small | buttons: noticeable but not dominating |
| Medium | dropdowns: sitting above the rest of the UI |
| Large | modal dialogs: capturing full attention |

**Establish an elevation system.** Like colour, type, and spacing, a fixed set speeds you up
and keeps things consistent. **Five options is usually plenty** (RUI); **three (small,
medium, large) works well for most projects** (PUI). Define the smallest and largest, then
fill the middle with shadows that increase fairly linearly.

**Shadow colour: use the darkest variation from your palette, not black** (PUI). It makes
the shadow fit the rest of the interface.

**Light must come from above.** Never offset a shadow upward; the eye is not used to seeing
it and it reads as wrong. (RUI, PUI, CT)

**CT's soft-shadow defaults**: blur above 30, opacity below 20%, for a natural, non-tiring
result. Note this applies to **soft elevation shadows**, not to the sharp edge-lighting
shadows described above. CT also recommends **layering several shadow values** on the same
element for realism, which is RUI's two-part shadow.

**Shadows as interaction feedback** (RUI). Shadows are also cues during interaction. A
sortable list item that gains a shadow when clicked pops forward above the others and makes
it obvious it can be dragged. A button that switches to a smaller shadow (or loses it) on
click feels pressed into the page.

**This is the trick for choosing a shadow:** do not think about the shadow. Think about
where you want the element to sit on the z-axis and assign the shadow that matches.

## Shadows can have two parts (RUI)

Good shadows on well-made sites are often two shadows, each doing a specific job.

1. **The large soft one**: considerable vertical offset, large blur radius. Simulates the
   shadow cast behind an object by a direct light source.
2. **The tight dark one**: less vertical offset, smaller blur radius. Simulates the shadowed
   area underneath an object, where even ambient light struggles to reach.

Together you get far more control than one shadow allows: the large shadow stays subtle
while the edges stay defined.

**Account for elevation.** As an object moves away from a surface, the small dark
ambient-occlusion shadow disappears (try it with something on your desk). So **make the
tight shadow more subtle as elevation rises**: quite distinct at your lowest elevation,
almost or completely invisible at your highest.

## Depth without shadows

**Colour creates depth** (RUI, PUI). Lighter objects feel closer, darker feel further away,
especially between shades of the same colour.

- Lighter than the background → raised
- Darker than the background → inset, like a well

PUI's demonstration: white cards on a grey background look more elevated than white cards
on a white background, **with no shadow at all**.

This applies to non-flat designs too. Colour is just another tool for conveying distance.

**Solid shadows** (RUI). Short, vertically offset shadows with **no blur at all**. A way to
lift a card or button off the page while keeping a flat aesthetic.

**Even flat designs have depth.** "Flat design" usually means no shadows, gradients, or
light-mimicking effects. The most effective flat designs still convey depth; they just do it
with colour and solid shadows.

## Dark mode shadows (CT)

**Never use a white shadow in dark mode.** It creates a harsh contrast between element and
background, does not fit, and is tiring.

Use a **darker shade of the element's own colour** and a lighter tint of the background.

## Overlap elements to create layers (RUI)

One of the most effective ways to create depth.

- Instead of containing a card entirely inside another element, **offset it so it crosses
  the transition between two backgrounds.**
- Make an element **taller than its parent** so it overlaps on both sides.
- Overlapping works on small components too, like carousel controls sitting over the image
  edge.

**Overlapping images** clash easily. The fix: give the images an **invisible border** in the
background colour, so there is always a gap between them. You keep the layered look with
none of the clashing.

## Gradients (CT)

A gradient is the gradual blend from one colour to another. It makes things feel less flat,
because real life is not flat colour. Gradients appear in typography, buttons, cards,
headers, and illustrations.

**Types:**

| Type | Construction | Use for |
|---|---|---|
| **Linear** | transition between two or more colours, oblique, horizontal, or vertical | square and polygonal shapes. **Lightest colour at the top**, because light naturally comes from above |
| **Radial** | one colour at the centre point, another at the edge | round shapes; creates a 3D effect if the colours are right |
| **Angular / conic** | colour changes relative to a centre point, between a defined start and end edge | decorative |

**Rules:**

- Use **soft colour transitions**; harsh ones do not read as smooth
- **No more than three colours** in a small shape
- Keep **symmetry between colour stops**
- A gradient from a primary colour into its own tints or shades is always safe
- A gradient between a primary and its **complementary** produces a muddy grey in the
  middle, which is not attractive. Fix it by **adding a third colour from between them on
  the wheel**
- Nature is a reliable source of gradient palettes

**RUI's related advice for backgrounds:** for a slight gradient background, use two hues no
more than about 30° apart.

## Border radius

**Three predefined options** (PUI): 8pt, 16pt, 32pt for small, medium, and large elements
respectively.

**Radius carries personality** (RUI):

- Small radius: fairly neutral, communicates little on its own
- Large radius: playful
- No radius: serious, formal

**Whatever you choose, stay consistent.** Mixing square and rounded corners in the same
interface almost always looks worse than committing to one. (RUI)

**Rounded corners are easier to process** (CT, citing "Why Rounded Corners Are Easier on the
Eyes"): sharp corners create focus **outside** the rectangle, rounded corners create focus
**inside** it, which puts more attention on the label and the action. CT applies the same
reasoning to icons.

**Nesting rule** (CT): an image inside a card gets a **smaller** radius than the card
itself. And when an image is raised out of a card, the text below needs a few pixels more
margin than the image, or it reads as misaligned.

**CT's navbar rule**: radius above 6px reads friendlier, and a button inside a navbar should
share the navbar's radius.
