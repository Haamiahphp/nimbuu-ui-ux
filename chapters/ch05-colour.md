# Ch05: Colour

Source keys: **RUI** = Refactoring UI · **PUI** = Practical UI · **CT** = Creative Tim.

---

## Colour spaces

**Ditch hex for HSL** (RUI). Hex and RGB are the common web formats and the least useful:
colours that look closely related look nothing alike in code. HSL represents colour with
attributes the eye actually perceives.

- **Hue**: position on the colour wheel, in degrees. 0° red, 120° green, 240° blue.
- **Saturation**: how vivid. 0% is grey, 100% is intense. **Without saturation, hue is
  irrelevant**: rotating hue at 0% saturation changes nothing.
- **Lightness**: how close to black or white. 0% black, 100% white, 50% is the pure hue.

**HSL is not HSB** (RUI, PUI, CT). In HSB, 0% brightness is always black, but 100%
brightness is only white when saturation is 0. At 100% saturation, 100% HSB brightness
equals 100% saturation and 50% HSL lightness. HSB is more common in design tools; browsers
only understand HSL. **Design in HSB, ship HSL.**

**Tints and shades** (CT): increasing lightness adds white (tints), decreasing it adds
black (shades).

## Avoid pure black (PUI, CT, RUI)

Black has 0% brightness, white has 100%. That gap makes the eye work harder and causes
strain and fatigue on extended reading. **Use a very dark grey instead**, both for text on
white and as the background in dark mode.

Pure black background with white text is worse: it removes all light from the screen, the
eye opens wider to absorb more, and the white letters bleed into the background. This is
**halation**, and it especially affects people with astigmatism. (CT)

RUI agrees from the other direction: true black looks unnatural, so start your grey ramp at
a really dark grey and work up to white.

## Contrast

**WCAG 2.1 AA** (PUI, RUI). Contrast is the ratio of perceived brightness between two
colours, 1:1 to 21:1.

| Requirement | Ratio |
|---|---|
| Small text, ≤18px | **4.5:1** |
| Large text: ≥24px regular, or ≥18px bold | **3:1** |
| UI elements: form fields, radio buttons, checkboxes, toggles, steppers, button shapes, meaningful icons | **3:1** |
| Decorative styles that convey no meaning | no minimum |

**The elements that fail most often are not text.** Form field borders are the single most
common accessibility mistake (PUI): a light border looks nice and disappears for someone
with a vision impairment, or for a sighted person outdoors. Without a visible border, it is
unclear how to interact with the field at all.

PUI's failing-dialog example, six failures on one screen: close icon under 3:1, secondary
text under 4.5:1, search field border under 3:1, placeholder text under 4.5:1, button
background against white text under 4.5:1, link text under 4.5:1.

**APCA** (PUI, WCAG 3 draft). Measured in numbers, not ratios; higher is better; depends on
size *and* weight; and it is **directional**, so the same pair scores differently as text
on background vs. background on text.

| Value | Use |
|---|---|
| 90 | Preferred for body text (≥14px regular) |
| 75 | Minimum for body text (≥18px regular) |
| 60 | Minimum for other text (≥24px regular, ≥16px bold) |
| 45 | Minimum for large text (≥36px regular, ≥24px bold) and UI elements |
| 30 | Absolute minimum: placeholder text, disabled button text |
| 15 | Minimum for non-text elements |

Where WCAG 2 gets it wrong: white text on an orange button fails WCAG 2 (3.04:1) while
black text passes (4.5:1), even though the white is clearly easier to read. APCA scores it
the other way, matching perception. WCAG 2 also does not work well for dark backgrounds and
passes text that is genuinely hard to read.

**Decision:** personal projects, use APCA, it produces a more accessible result. Commercial
projects where compliance is required, **stick with WCAG 2 until WCAG 3 ships**, and try to
pass both.

**Accessible does not have to mean ugly** (RUI). Two techniques:

- **Flip the contrast.** White text on a colour needs a surprisingly dark colour to reach
  4.5:1, and dark backgrounds grab attention you may not want to spend. Instead, use **dark
  coloured text on a light coloured background.** The colour still supports the text, it is
  far less in-your-face, and it stops fighting the other actions on the page.
- **Rotate the hue.** Coloured text on a coloured background is the hardest case. Adjusting
  only lightness and saturation forces you close to pure white, which kills the difference
  between primary and secondary text. Because some hues are inherently brighter, **rotate
  toward a brighter hue (cyan, magenta, yellow)** to gain contrast without going white.

## Never rely on colour alone (RUI, PUI)

Many kinds of colour blindness exist; red-green is the common one, and some people see no
colour at all.

- Metric cards where up is green and down is red: a red-green colour-blind user cannot tell
  whether the metric improved. **Add directional icons.**
- Form errors marked only in red: remove colour and nothing distinguishes the field.
  **Add an icon, a thicker border, and a background shade.** This also makes the error more
  obvious to everyone else.
- A blue text link inside body text: remove colour and it looks like plain text.
  **Underline it.**
- Trend lines on a graph, each a different colour: **use contrast instead**, light vs.
  dark. Telling light from dark is far easier than telling two hues apart.

**Always use colour to support something the design already says. Never as the only means
of communication.**

## System colours (PUI, CT)

Three, using traffic-light conventions people already hold:

- **Red (error)**: negative message, error, system failure needing urgent attention
- **Amber (warning)**: be cautious, this action could be risky
- **Green (success)**: positive message, action completed as expected

CT adds **blue = info**.

System colours used for text need 4.5:1. Used only for components and icons, 3:1. And they
still need a non-colour cue, usually an icon.

**If the brand colour is one of these**, do not also use it for actions, or meanings
collide. Use the darkest palette variation for interactive elements instead, or blue, which
people already associate with links and buttons. (PUI)

## Choosing a brand colour (PUI)

**Colour psychology is not universal.** Green means nature and growth; yellow means warmth
and positivity. Nice in theory, unreliable in practice, because meanings differ by culture,
by personal experience, by kind of colour blindness, by surrounding colours and shapes, and
by which tint or shade you use.

Practical tips:

- Use colour psychology as a loose guideline only
- Test the colour with users
- Choose something distinctive so the brand stands out
- Remember that some colours carry strong meaning; red in particular is a system colour and
  using it for ordinary elements causes confusion

**Use one brand colour** alongside black and white. Most top brands do, and it works
especially well in UI because you can spend that colour purposefully on interactive
elements.

**Multiple brand colours**: use the **highest-contrast one for interactive elements** and
the others sparingly for decoration (backgrounds, borders, icons, illustrations). Never
more than one colour for interactive elements.

## Black and white first (PUI)

Many brands stay black and white (including greys) for a timeless look. Black and white is
especially good at highlighting content, because there is less to distract.

**Design the interface without colour first, whatever the brand.** It forces you to solve
spacing, size, layout, and contrast without colour as a crutch. RUI says the same thing:
design in grayscale so spacing, contrast, and size do all the heavy lifting, and you end up
with a clearer interface with a strong hierarchy that colour then enhances.

Proportion sets the personality: mostly white backgrounds read simple, classic, minimal;
mostly dark read dramatic, powerful, luxurious.

**A tinge of colour** in the black and white keeps most of the benefit while shifting the
mood.

## Apply the brand colour to interactive elements (PUI)

Use colour sparingly and with purpose. Start black and white, introduce colour where it
carries meaning.

**Apply the brand colour to interactive elements: text links and buttons.** This teaches
people what is interactive. You do not need it on every interactive element, because some
already carry cues (cards, tabs, nav). **The rule that matters: never put the brand colour
on a non-interactive element.** A coloured heading gets mistaken for a link.

The brand colour needs 4.5:1 against the main background, light or dark, because it will
carry link and button text. If it does not reach that, you may be able to darken or lighten
it slightly without losing recognition. If it is far off, see the two escape hatches below.

## Palette construction: PUI's five variations

**Use this for a new or simple product.** One brand colour plus five variations, each with
a stated job and a stated contrast requirement.

**Method:** start from the brand hue and change only saturation and brightness. Using
variations of the brand colour instead of neutral greys gives a more cohesive look and a
stronger brand presence. (For a neutral palette, set saturation to 0.)

### Light palette (worked example, hue 230)

| Role | HSB | Used for | Requirement |
|---|---|---|---|
| **Primary** | 230, 70, 80 | actions: links, buttons | ≥4.5:1 vs. lightest |
| **Darkest** | 230, 60, 20 | primary text: headings, body, labels | ≥4.5:1 vs. lightest |
| **Dark** | 230, 30, 45 | secondary / supporting text | ≥4.5:1 vs. lightest |
| **Medium** | 230, 20, 66 | non-decorative borders (form inputs) | ≥3:1 vs. lightest |
| **Light** | 230, 10, 95 | decorative borders | decorative, no minimum |
| **Lightest** | 230, 2, 98 | alternate backgrounds | must let the above pass |
| **White** | 0, 0, 100 | main background | must let the above pass |

Construction: greatly decrease brightness from primary to get **darkest** (because it is so
dark, saturate it heavily). Then repeatedly **increase brightness and decrease saturation**
to walk up to dark, medium, light, lightest. Each aims for a grey with a tinge of the
primary hue.

The key distinction: **non-decorative borders are the ones that identify an interface
element**, like a form field's outline. Those need 3:1. **Decorative borders** just
emphasise separation, and removing them would not hurt usability, so they can be light.

### Dark palette (worked example, hue 166)

| Role | HSB | Used for |
|---|---|---|
| **Primary** | 166, 50, 90 | actions |
| **White** | 0, 0, 100 | heading text (highest contrast on dark) |
| **Lightest** | 166, 4, 80 | secondary text |
| **Light** | 166, 6, 65 | non-decorative borders |
| **Medium** | 166, 8, 33 | decorative borders |
| **Dark** | 166, 10, 23 | alternate backgrounds |
| **Darkest** | 166, 12, 15 | main background |

Same structure, inverted. Contrast requirements are measured against the **dark** variation.

### The two escape hatches

**Brand colour too light** (yellow, for example) to reach 4.5:1 against white:

- Use the **darkest variation** for button text, links, and other interactive elements
- Add a border to buttons so the shape reaches 3:1
- A text shadow on white button text can also help
- Or use the light brand colour in a **dark interface**, where it has room to contrast

**Brand colour too dark** to reach 4.5:1 against a dark background:

- Use **white** for button text, links, and other interactive elements
- Add a border to the button so the shape reaches 3:1, using the light variation, which is
  designed for non-decorative borders

## Palette construction: RUI's nine-step ramps

**Use this when you outgrow the five-variation palette:** data visualisation, many semantic
states, dense dashboards.

**You cannot build anything with five hex codes.** A real palette has three categories:

- **Greys.** Text, backgrounds, panels, form controls. Almost everything in an interface is
  grey. Three or four shades sound like plenty and are not: you will immediately want
  something between shade 2 and shade 3. **8 to 10 shades.** Start at a really dark grey,
  not black, and work up to white in steady increments.
- **Primary colour(s).** One, maybe two. The colour that makes people think of Facebook as
  "blue". **5 to 10 shades.** Ultra-light shades tint alert backgrounds; dark shades work
  for text.
- **Accent colours.** For communicating specific things: an eye-grabbing colour for a new
  feature, red for destructive confirmation, yellow for warnings, green for positive
  trends. Multiple shades each, even though they are used sparingly. If you need colour to
  distinguish categories (graph lines, calendar events, tags), you need more.

A complex UI can genuinely need ten colours with 5 to 10 shades each.

**Define shades up front. Never generate them on the fly** with `lighten()` / `darken()`,
which is how you end up with 35 near-identical blues.

**The construction:**

1. **Base colour first.** The middle of the ramp. For primary and accent colours, pick a
   shade that would work well as a button background. There is no science; every colour
   behaves differently.
2. **Find the edges.** Darkest and lightest. Think about where they will be used: the
   darkest is usually text, the lightest tints a background. An alert component uses both,
   so it is a good place to pick them. Start from the base hue and adjust saturation and
   lightness.
3. **Fill the gaps.** Call darkest 900, base 500, lightest 100. Pick 700 and 300 (each
   should feel like the perfect compromise between its neighbours), which opens four more
   holes: 800, 600, 400, 200. Fill those the same way. **Nine is a good number** because it
   divides cleanly.

**Greys:** the base matters less. Pick the darkest by choosing the colour for your darkest
text, and the lightest by choosing a subtle off-white background. Fill in between.

**It is not a science.** Expect to tweak saturation on a shade once you use it in a real
design. Trust your eyes, not the numbers. But do not add new shades casually.

## Saturation, lightness, and perceived brightness (RUI)

**Do not let lightness kill your saturation.** In HSL, as a colour approaches 0% or 100%
lightness, saturation has less effect: the same saturation value at 50% lightness looks
more colourful than at 90%. **Increase saturation as lightness moves away from 50%**, or
your light and dark shades look washed out. It is subtle, and it adds up over a large
surface.

**Perceived brightness.** Every hue has an inherent perceived brightness. Yellow and blue
can have identical HSL lightness and the yellow looks lighter. Sampling hues at 100%
saturation and 50% lightness gives three local **minimums** (red, green, blue) and three
local **maximums** (yellow, cyan, magenta).

**Change brightness by rotating hue.** Adjusting lightness lightens or darkens but also
drains intensity, pulling the colour toward white or black. Rotating hue changes brightness
while keeping intensity.

- To **lighten**, rotate toward the nearest bright hue: 60°, 180°, or 300°
- To **darken**, rotate toward the nearest dark hue: 0°, 120°, or 240°

This is how you build a good yellow ramp: rotate toward orange as you decrease lightness,
so the dark shades feel warm and rich instead of dull and brown.

**Never rotate more than 20 to 30°**, or it reads as a different colour rather than a
lighter or darker one. You can combine both approaches.

## Greys do not have to be grey (RUI, PUI, CT)

True grey is 0% saturation and has no colour at all. Most greys we like are saturated,
which is what makes them feel warm or cool.

- **Cool greys**: saturate with a little blue
- **Warm greys**: saturate with a little yellow or orange
- **Monochromatic**: saturate with the brand hue (PUI)
- If the primary colour is cold, make all the greys cold; if warm, warm (CT)

**Increase saturation for the lighter and darker shades** to maintain a consistent
temperature, or those shades look washed out next to the ones near 50% lightness.

How much is up to you: a little to tip the temperature, or a lot to commit.

## Light, dark, and mixed interfaces (PUI)

**Light interfaces** are more common and generally the safest option: simple, legible,
familiar. Most brands choose a light, clean aesthetic for universal appeal.

**Dark interfaces** are growing fast. Some brands choose dark for a dramatic, powerful, or
luxurious feel. Evidence on eye strain is genuinely conflicting: dark may reduce strain by
being less bright, and dark detail can be hard to see in bright environments. So **dark
interfaces especially need sufficient contrast.**

**Mixed** is common and useful: splitting an interface into light and dark areas helps with
grouping and hierarchy.

**Dark mode from the palette perspective** (CT): tints create greater contrast on dark than
shades do.

## Proportion: 60/30/10 (CT)

- 60% dominant hue, usually neutral
- 30% secondary colour, complementary or another grey
- 10% accent

## Colour wheel schemes (CT)

Useful vocabulary when you do need more than one hue:

| Scheme | Construction | Character |
|---|---|---|
| **Complementary** | opposite sides of the wheel | high contrast, high impact |
| **Analogous** | three side by side | pick one dominant, others as accents |
| **Split-complementary** | one primary + the two neighbours of its complement | softer than complementary |
| **Triadic** | three forming a triangle | high contrast, bold |
| **Rectangular** | two complementary pairs | four contrasting colours |
| **Monochromatic** | one colour with its tints and shades | subtle, balanced, clean; the default for UI |

CT's extra tip: nature is a reliable palette source, because the eye sees those
combinations daily.

## Match photo colour temperature (PUI)

Colour temperature is the measure of the colour of light; some photos read warm/orange,
others cool/blue. If your palette is cool, cooler photos create a more cohesive feel, and
vice versa. Adjust in a photo editor.

**Not for product photos**, where realistic colour matters. This is for decorative imagery.
