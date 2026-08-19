# Ch03: Visual hierarchy

Source keys: **RUI** = Refactoring UI · **PUI** = Practical UI · **CT** = Creative Tim.

---

## The core claim (RUI)

When people think visual design is "styling things so they look good", it feels
unreachable without innate talent. But the single biggest factor in something looking good
has nothing to do with superficial styling.

**Visual hierarchy** is how important elements appear relative to one another. It is the
most effective tool you have for making something feel designed.

When everything competes for attention, the screen reads as one noisy wall of content and
nothing looks important. Deliberately de-emphasise the secondary and tertiary content and
highlight what matters, and the result is immediately more pleasing **even though the
colour scheme, typeface, and layout have not changed.**

## The six levers (PUI)

Create hierarchy with variations in:

| Lever | Rule |
|---|---|
| **Size** | Important elements larger |
| **Colour** | Brighter, richer, warmer, higher-contrast for important elements |
| **Contrast** | Style important elements differently so they stand out |
| **Spacing** | Surround important elements with more space |
| **Position** | Important elements near the top, or first in a row |
| **Depth** | Elevate important elements so they appear closer |

## Size is not everything (RUI)

Relying on font size alone gives you primary content that is too large and secondary
content that is too small. Use **font weight** or **colour** to do the same job.

- Making a primary element bolder lets you keep a reasonable font size, and often
  communicates importance better anyway.
- Making supporting text a softer colour instead of a tiny size marks it as secondary
  while sacrificing less readability.

**Stick to two or three text colours:**

- A dark colour for primary content (an article headline)
- A grey for secondary content (the publish date)
- A lighter grey for tertiary content (a footer copyright)

**Two font weights are enough for UI:** normal (400 or 500 depending on the typeface) for
most text, heavier (600 or 700) for emphasis. **Stay away from weights under 400** for UI
work. If you are considering a lighter weight to de-emphasise, use a lighter colour or a
smaller size instead.

## Do not use grey text on coloured backgrounds (RUI)

Grey on white works because it **reduces contrast**, not because it is grey. On a coloured
background, grey does not achieve the same thing.

The obvious fix, white text at reduced opacity, produces text that looks dull, washed out,
and sometimes disabled. Worse, over an image or pattern the background shows through the
letterforms.

**Hand-pick a new colour based on the background colour.** Same hue, then adjust saturation
and lightness until it looks right. You get reduced contrast without the faded look.

## Emphasise by de-emphasising (RUI)

Sometimes the main element will not stand out and there is nothing left to add to it.

Instead of pushing that element harder, **figure out how to de-emphasise what competes
with it.**

- An active nav item that will not pop even with a different colour: give the *inactive*
  items a softer colour so they sit back.
- A sidebar competing with the main content: remove its background colour and let the
  content sit directly on the page background.

## Labels are a last resort (RUI)

When presenting data, the naive `label: value` format gives every piece of data equal
emphasis, which makes hierarchy impossible.

**You may not need a label at all.** Format often tells you: `janedoe@example.com` is an
email, `(555) 765-4321` is a phone number, `$19.99` is a price. When format is not enough,
context often is: "Customer Support" under a name in an employee directory needs no
"Department:".

**Combine the label into the value.** `In stock: 12` becomes `12 left in stock`.
`Bedrooms: 3` becomes `3 bedrooms`. Now the whole thing is one stylable unit.

**When you do need labels, they are secondary.** Multiple similar data points that must be
scannable, like a dashboard, need labels. Add them, then de-emphasise: smaller, lower
contrast, lighter weight, or all three. The data is what matters.

**Exception: when the label is what people scan for.** On information-dense pages like
technical specifications, someone looking for a phone's dimensions scans for "depth", not
"7.6mm". Emphasise the label there. Do not crush the value though: a darker colour for the
label and slightly lighter for the value is usually enough.

## Separate visual hierarchy from document hierarchy (RUI)

Semantic markup matters, but browsers give `h1` through `h6` progressively smaller default
sizes, and we are trained to believe an `h1` should be big. That is fine for articles and
documentation; it is bad for application UI.

Marking up "Manage Account" as an `h1` is semantically correct. Making it huge because it
is an `h1` is not. **Section titles usually act more like labels than headings**: they are
supporting content, the section content is the focus. So titles are often quite small.
Taken to the extreme, keep the title in the markup for accessibility and hide it visually
when the content speaks for itself.

**Pick elements for semantics, style them for hierarchy.**

## Balance weight and contrast (RUI)

Bold text feels emphasised because it covers more surface area: more pixels are text than
background in the same space. That relationship applies to everything, not just type.

**Use contrast to compensate for weight.** Icons, especially solid ones, are heavy and
cover a lot of surface area, so an icon next to text tends to dominate. You cannot change
an icon's weight, so **lower its contrast with a softer colour**. Reducing contrast works
as a counterbalance: heavier elements feel lighter without changing weight.

**Use weight to compensate for contrast.** The reverse: a 1px border that is too subtle in
a soft colour, where darkening it would make the design harsh. **Make it thicker instead.**
You get emphasis while keeping the soft look.

## Semantics are secondary (RUI)

Every action on a page sits somewhere in a pyramid of importance. Most pages have one true
primary action, a couple of secondary actions, and a few tertiary ones.

- **Primary** should be obvious: solid, high-contrast background.
- **Secondary** should be clear but not prominent: outline styles or lower-contrast fills.
- **Tertiary** should be discoverable but unobtrusive: style them like links.

**Destructive does not mean big, red, and bold.** If a destructive action is not the
primary action on the page, give it a secondary or tertiary treatment. Then put the big
red bold styling on the confirmation step, where destroying really *is* the primary action.

## Use colour for hierarchy (PUI)

Three colour properties do hierarchy work:

- **Saturation.** More saturated = more important. Saturated colour for links and buttons.
- **Hue.** Some hues are inherently more prominent. Red stands out, which is one reason it
  signals urgent errors. Do not spend that prominence on something ordinary.
- **Contrast.** Higher contrast = more important. Headings darker than body text.

## Use depth for hierarchy (PUI)

Higher elevation reads as closer and more prominent. Elevation also makes elements feel
interactive.

PUI's notification-screen example: elevating the top header above the feed keeps the back
navigation reachable and visible; elevating the primary button higher still makes it the
most prominent element on screen.

## The Squint Test (PUI)

Squint at your design. You should still be able to tell what the most important elements
are and what the interface is for. Alternatives: step back from the screen, zoom out, or
blur the design.

Use the same test for white space: if you squint and cannot distinguish elements from one
another, increase spacing.

## Worked example: fixing hierarchy step by step (PUI)

Starting point: a property booking screen rendered as a plain `label: value` table. Every
element has the same visual weight. Nothing but row order suggests importance.

**Step 1. Group and order.**
Group related information into sections. Order the items inside each section by
importance, then order the sections by importance, most important toward the top. This
produces four sections: (1) name, rating, location, (2) price and book action, (3)
property details, (4) description.

**Step 2. Style section 1 by importance.**
Name: large, bold, darkest (heading) colour, so it stands out most. Location: secondary,
so smaller, regular weight, dark (secondary text) colour. Rating: replace text with star
icons for scannability and convention (Jakob's Law).

**Step 3. Style section 2, the action.**
Elevate it with a shadow and stick it to the bottom of the screen so it is always visible
and within thumb reach. Make the CTA a primary button in the action colour. Make the price
bigger and bolder and place it **last**, next to the button, because the Serial Position
Effect means first and last are best remembered.

**Step 4. Style section 3, the details.**
Icons plus text labels for scannability; making them look alike groups them. Icons are
prominent by nature, so use **unfilled** icons in the medium (border) colour to hold them
back. Labels in the dark (secondary) colour, not the darkest, so they stay below the name.

**Step 5. Style section 4, the description.**
Drop the "Description:" label; it is obvious. Dark (secondary) colour, regular weight, so
it sits below section 2.

Nothing here changed the content. Size, colour, contrast, spacing, position, and depth did
all the work.
