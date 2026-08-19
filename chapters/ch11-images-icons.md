# Ch11: Images, icons, and illustrations

Source keys: **RUI** = Refactoring UI · **PUI** = Practical UI · **CT** = Creative Tim.

---

## Photography

**Use good photos** (RUI). Bad photos ruin a design even when everything else is right. Two
options only: hire a professional photographer if you need specific images, or use
high-quality stock (Unsplash, Pexels, Pixabay) if your needs are generic. Great photos are
about lighting, composition, and colour, skills that take years, not about an expensive
camera.

**Never design with placeholders expecting to swap in phone photos later. It never works.**

**Image quality** (CT): compress before uploading, both for load time and because a blurry
image signals low quality and reflects badly on the brand.

**Consistency** (CT): find a style that fits the audience and write simple guidelines, like
a moodboard. When using stock, make sure the source has a similar style available for future
images, so style, colour tone, and composition stay consistent.

**Be suggestive, not decorative** (CT): images that do not match the context confuse people.
Know the brand well enough to choose serious or playful appropriately. The image must be
relevant and evoke the right feeling.

**Images should have a focus point** so they can be cropped without losing context (CT).
Rule of thumb: **if it is hard to interpret on a small screen, it is probably not the right
photo.** Test images at different sizes and aspect ratios.

**Prefer human images** (CT): people convey confidence, nature conveys calm, animals convey
playfulness. Avoid harsh, cold images that carry no positive feeling.

## Text on images needs consistent contrast (RUI, PUI)

The reason a headline on a hero image never quite works is that **the problem is the image,
not the text**. Photos are dynamic: white text looks great in the dark areas and disappears
in the light ones; dark text does the reverse.

**You must reduce the image's dynamics.** Five techniques:

1. **Add an overlay.** A semi-transparent black overlay tones down the light areas so light
   text stands out; a white overlay brightens the dark areas so dark text stands out. The
   compromise is that you lighten or darken the whole image, not just the problem areas.
   PUI's specification: darkest palette colour at **50% opacity**.
2. **Lower the image contrast** itself, for more control. Adjust brightness to compensate,
   because lowering contrast changes how light or dark the image feels overall.
3. **Colourise the image** with a single colour: lower the contrast, desaturate, then add a
   solid fill in **multiply** blend mode. Also a good way to make a photo sit with your brand
   colours.
4. **Add a text shadow**, when you want to preserve more of the image's dynamics. It should
   look like a **subtle glow, not a shadow**: large blur radius, no offset. Still reduce the
   image contrast, just less.
5. **A linear gradient overlay** (PUI): darkest palette colour at 90% opacity at the bottom,
   fading to 0% halfway up. A text shadow on top raises contrast further.

PUI adds two more options: **blur the background image** in addition to a semi-transparent
overlay; or use a **solid text background** (the video-caption approach), white text on the
darkest palette colour.

**Whichever you use, the text must still meet WCAG 2.1 AA**: 4.5:1 for text ≤18px, 3:1 for
large text. (PUI)

**Filter opacity guidance** (CT): usually black or the primary colour, opacity between 50%
and 80%, enough that image detail is still visible.

## Everything has an intended size (RUI)

Scaling up bitmaps is obviously bad. The non-obvious failures:

**Do not scale up icons.** SVGs do not degrade, but an icon **drawn** at 16 to 24px never
looks professional blown up 3× or 4×. It lacks detail and looks disproportionately chunky.
If small icons are all you have, **enclose them in another shape with a background colour**.
The icon stays near its intended size while the shape fills the larger space.

**Do not scale down screenshots.** Shrinking a full screenshot by 70% crams too much detail
into too little space: your 16px app font becomes a 4px screenshot font. Instead:

- Take the screenshot at a **smaller screen size** (your tablet layout) and give it plenty of
  room
- Or take a **partial screenshot**, so it fits in less space without scaling
- Or, if you truly need a whole-app screenshot in a tight space, **draw a simplified version
  of the UI**: details removed, small text replaced with simple lines. It communicates the
  big-picture design without inviting people to squint

**Do not scale down icons either.** Favicons are the extreme case: shrinking a 128px logo to
16px turns to mush as the browser tries to render all that detail. **Redraw a simplified
version at the target size**, so you control the compromises instead of the browser.

## Beware user-uploaded content (RUI)

With user uploads you cannot fine-tune contrast, adjust colours, or crop well. Two defences:

**Control shape and size.** Displaying user images at their intrinsic aspect ratio wrecks a
layout, especially with many images on screen. **Centre them inside fixed containers and
crop the overflow** (`background-size: cover`).

**Prevent background bleed.** When a user's image has a background similar to your UI's
background, the two bleed together and the image loses its shape. **Do not use a border**,
which usually clashes with the colours in the image. Use a **subtle inner box shadow**, which
most people will not even notice. A semi-transparent inner border works too if you dislike
the slight inset look.

## Icons

**Styles** (CT). The most common are **outline**, **glyph** (solid), and **duo-tone**,
because they are easiest to read and understand. Gradient and frozen icons are more striking
and get tiring when repeated. 3D icons look good only at large sizes.

**Never mix icon styles in one project.** Inconsistency confuses people. Pick one icon pack
so everything follows a single design.

**Three functions** (CT):

| Function | Purpose |
|---|---|
| **Clarifying** | Illustrates the adjacent text. Activates two channels of perception at once: people who read the icon instantly skip the text, people who do not read the text instead. Lowers misinterpretation risk |
| **Interactive** | Sits in an interactive area and performs the action it symbolises. Core to navigation |
| **Decorative** | Aesthetic appeal, often used as small illustrations |

**Using them correctly** (CT):

- **Easy to understand.** Too much detail means the meaning can be read differently.
  The simpler, the better
- **Scalable and flexible.** An icon must hold its integrity and readability at different
  sizes and resolutions. **Draw inside a frame**: 16×16, 24×24, or 32×32px. Set the frame
  size, fit the icon to the frame, and resizing the frame resizes the icon predictably
- **Consistency.** Three to four colours maximum. **Line width must be the same across all
  icons** and should suit the weight of the text they sit with
- Rounded icons are more user-friendly, for the same reason rounded buttons are

**Icons without labels are a usability risk** (PUI): people may not know what they mean, and
the risk is greater for cognitive and vision impairments. Add labels unless the icon is
universally understood in context.

**Icon prominence** (PUI, RUI). Icons, especially solid ones, are visually heavy and tend to
dominate the text beside them. You cannot change an icon's weight, so:

- **Lower the contrast**: use the medium palette variation instead of the dark one
- Use **unfilled** icons when you need them to sit back
- Match the icon's stroke weight and size to the text where you can

**Do not use opacity for this.** CT recommends 50 to 60% opacity for navbar and sidebar
icons; RUI and PUI both say to hand-pick a lower-contrast colour instead, because
transparency drains saturation and lets backgrounds show through. **Follow RUI and PUI.**

**Free icon sources** (CT): icons8.com, materialdesignicons.com, nucleoapp.com/free-icons,
figma.com/community, worldvectorlogo.com.

## Illustrations (CT)

People need about 1/10 of a second to form a general perception of a visual scene, which is
impossible with text. Every element of an illustration (lines, shapes, colours, facial
expressions, curve dynamics) affects emotion, so illustrations can connect an experience to
someone's feelings in the first seconds.

**How to use them:**

- **Details must be visible.** Avoid illustrations in small spaces at small sizes; a
  hard-to-read illustration serves nothing. For small spaces, use the kind of illustration
  that behaves like a clarifying icon
- **Consistency.** Illustrations tell a story. Across different sections they should share
  colour tones, and where there is a character, it should be the same character in different
  poses or locations
- **Not always.** Sometimes real images are more suitable. If the user needs to see the
  product exactly as it is, a drawing or a 3D render is the wrong choice

**Where they work best:** hero images, onboarding, **empty states**, error pages. They are
not restricted to those; they fit wherever an image fits.

**Free illustration sources** (CT): iradesign.io, blush.design, drawkit.com,
figma.com/community.

## Do not overlook empty states (RUI)

If your feature depends on user-generated content, **the empty state is the first thing a
new user sees.** Treat it as a priority, not an afterthought.

- **Incorporate an image or illustration** to grab attention
- **Emphasise the call to action** to encourage the next step
- **Hide the supporting UI.** Tabs and filters that do nothing until content exists should
  not be shown at all

Empty states are a user's first interaction with a new product or feature. Use them to be
interesting and exciting rather than plain and boring.

## Logos in a UI (CT)

**Colour treatment:**

- **Coloured**: exactly as the brand presents them. Check the brand's usage guidelines first;
  most large companies publish do/don't rules
- **Grey**: often a better fit. If the brand offers no grey variant, create one by lowering
  the saturation, so you do not change the logo's concept

**Where they go and how:**

| Section | Treatment |
|---|---|
| **Header** | Common. First section people meet, so logos there give credibility and professionalism |
| **Pre-footer** | Also inspires confidence and site credibility |
| **Jobs section** | **Use coloured logos**, because job seekers recognise the company logo faster |
| **Review section** | Establishes credibility. **Do not create too much contrast, and avoid pure black. Use a light grey** |

**Scalability**: small logos are hard to notice. Make sure the logo is scalable and sized for
its context.

**Do not over-emphasise a logo strip**: the feature headings around it usually deserve more
attention.
