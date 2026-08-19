# Ch06: Typography

Source keys: **RUI** = Refactoring UI · **PUI** = Practical UI · **CT** = Creative Tim.

---

## Typeface vs. font (PUI, CT)

A **typeface** is a set of related fonts sharing a style: Helvetica. A **font** is a
specific variation within it: Helvetica Bold, Helvetica Regular.

**Five classifications** (PUI):

| Class | Character | UI use |
|---|---|---|
| **Serif** | decorative tails at stroke ends; traditional, classic, formal | some are legible small, some are display-only |
| **Sans serif** | no serifs; modern, simple | highly legible at all sizes; **the safe default** |
| **Script** | based on handwriting; formal or casual | low legibility, large sizes only, avoid in UI |
| **Display** | decorative, wide range of styles | designed for large sizes only, strong character |
| **Monospaced** | every character the same width | code; also numbers, for easier comparison |

## Use a single sans serif typeface (PUI)

Three reasons:

1. **Legibility.** Sans serifs are generally the most legible. The purpose of interface text
   is to communicate so people can finish a task. An illegible typeface makes the interface
   harder to read, understand, and use.
2. **Neutrality.** Sans serifs do not carry a strong mood, so they fit most brand
   personalities, they let the content be the focal point, and there is less chance of
   picking something unsuitable.
3. **Simplicity.** Fewer details means less distraction and lower cognitive load,
   especially if there is more than one typeface on screen.

This is not a claim that serifs are wrong. It is that a single sans serif is the safest
default until you have more experience.

## Choosing a typeface

**RUI's filters:**

- **Play it safe**: a fairly neutral sans serif, Helvetica-like. If you do not trust your
  taste, use the system font stack:
  `-apple-system, Segoe UI, Roboto, Noto Sans, Ubuntu, Cantarell, Helvetica Neue`.
  Not ambitious, but users are already used to seeing it.
- **Ignore typefaces with fewer than five weights.** Not always true, but families with
  many weights tend to be crafted with more care. Filtering Google Fonts to 10+ styles (to
  account for italics) cuts about 85% of the options, leaving under 50 sans serifs.
- **Optimise for legibility.** Fonts are designed for a purpose. Headline fonts have tighter
  letter-spacing and shorter lowercase letters (shorter x-height); text fonts have wider
  letter-spacing and taller lowercase. **Avoid condensed typefaces with short x-heights for
  main UI text.**
- **Trust the crowd.** Popular fonts are usually good fonts, and font directories let you
  sort by popularity. Especially useful when picking something with personality, like a
  serif.
- **Steal from people who care.** Inspect the sites you admire. Strong design teams often
  pick great fonts that the safe approaches never surface.

**PUI adds:** check multi-language support if the product needs it; look for OpenType
features (Mac and Windows support, better language coverage, advanced features); when in
doubt use the platform's default system typeface, which is tested and loads fast.

## A second typeface for headings (PUI)

Once you are confident, add a second typeface **for headings only**. Since it is never used
at small sizes, legibility stops constraining you and you can spend it on mood.

Rough mood mapping (subjective, culture-dependent, use loosely):

| Typeface style | Tends to feel |
|---|---|
| Sans serif | neutral, minimal, modern |
| Serif | traditional, established, classic |
| Rounded sans serif | fun, soft, playful |
| Casual script | personal, handmade |
| Formal script | formal, feminine, elegant |
| Light sans serif | chic, modern, luxurious |

RUI's version of the same idea, under "choose a personality": a serif for elegant or
classic, a rounded sans for playful, a neutral sans when other elements carry the
personality.

## Use regular and bold only (PUI, RUI)

Having many weights available does not mean using them. Many weights add noise, and make it
harder to use each one consistently.

- **Bold** for headings, to emphasise
- **Regular** for other, smaller text
- Reserve very thin or very thick weights for headings and large text
- **Never below 400 for UI text** (RUI). If you want to de-emphasise, use a lighter colour
  or a smaller size instead
- Some typefaces have a semi-bold you can use if bold is too heavy

PUI's before/after: a product page using thin, light, regular, medium, bold, and extra bold
reads cluttered because the eye processes six different weights. Regular and bold only
looks neater, is easier to understand, and speeds up design because there are fewer
decisions.

## Establish a type scale

**Most interfaces use far too many font sizes.** Without a rigid system it is common to
find every pixel value from 10 to 24px used somewhere. That produces inconsistency and
slows you down. (RUI)

**A linear scale does not work.** Small jumps are useful at the bottom of the scale; you do
not want to spend time deciding between 46 and 48px for a headline. (RUI)

### Modular / ratio scales (PUI)

Start from a base size for body text and multiply repeatedly by a ratio.

| Ratio | Name |
|---|---|
| 1.067 | Minor Second |
| 1.125 | Major Second |
| 1.200 | Minor Third |
| **1.250** | **Major Third** |
| 1.333 | Perfect Fourth |
| 1.414 | Augmented Fourth |
| 1.500 | Perfect Fifth |
| 1.618 | Golden Ratio |

**Small scales** (Major Second) for complex web apps, tools, and dashboards, where you need
more detail levels close together. **Large scales** (Perfect Fifth) for simpler interfaces
like marketing sites. **Responsive**: large scales can wrap headlines on mobile, so consider
switching to a smaller ratio there. **Round decimals** to whole numbers.

PUI's worked scale, base 18px at 1.250:

| Style | Size | Weight |
|---|---|---|
| Heading 1 | 44px | Bold |
| Heading 2 | 36px | Bold |
| Heading 3 | 28px | Bold |
| Heading 4 | 22px | Bold |
| Body | 18px | Regular |
| Small | 15px | Regular |

### RUI's objection, and the reconciliation

RUI argues against pure modular scales for interface work:

1. **Fractional values.** 16px base at 4:5 gives 31.25, 39.063, 48.828. Browsers round
   subpixels differently, so round them yourself if you use this approach.
2. **You usually need more sizes.** A rounded 3:4 scale gives 12, 16, 21, 28. In practice
   you will wish you had something between 12 and 16, and between 16 and 21. Tighten the
   ratio and you are just picking a scale that happens to match sizes you already wanted.

RUI's answer: **hand-craft the scale.** No rounding errors, total control over which sizes
exist.

**Reconciliation for this skill: generate with a ratio, round to whole px, then hand-tune.**
The ratio gives you a starting shape; your eyes finish it. CT's golden ratio (1.618) is too
coarse for UI, ignore it.

**Never use `em` for the scale** (RUI). `em` is relative to the current font size, so nested
elements compute off-scale: an element at `1.25em` (20px) makes `1em` equal 20px inside it,
so a child at `.875em` renders 17.5px, which is not a value in your scale. **Use px or rem.**

**Do not create text styles you do not need.** Every part of the system must earn its place
or it is noise. (PUI)

**Maximum 3 font sizes per section** (CT).

## Size

**Make long body text bigger** (PUI). Most websites have small text, especially older ones.
Screen sizes and resolutions grew; text should too. People read from about an arm's length
on any device. **Long body text at least 18px.** 14px is measurably harder to read.

CT: avoid text below 12px anywhere.

## Line-height

**Line-height is proportional** (RUI). The advice "1.5 is a good starting point" is not
wrong, but it is not one number for all situations.

**Account for line length.** Line spacing exists so the eye can find the next line when
text wraps. The further the eye must travel horizontally, the easier it is to lose your
place. **Line-height and paragraph width are proportional**: narrow content can use 1.5,
wide content may need 2.

**Account for font size.** Small text needs the extra spacing. Large text does not: the eye
needs less help. Large headlines can sit at 1. **Line-height and font size are inversely
proportional.**

**PUI's floor:** at least **1.5 (150%)** for long body text, for accessibility and
readability. 1.5 to 2 is the working range. The white space between lines stops people
rereading the same line and simply feels more comfortable.

**PUI's tuning rules:**

- Longer lines need a taller line-height
- Darker and heavier typefaces need a taller line-height, to lighten and separate lines
- Typefaces that look larger at the same nominal size need a taller line-height

**Headings** (PUI, CT): decrease line-height as size increases. Because line-height is
relative, a heading and a paragraph both at 1.6 produce very different actual gaps. PUI's
worked fix: heading at 24px drops to 1.3 while the 18px body stays at 1.6, producing a
consistent visual gap. CT: 1.6× for small text; for text above 32pt, 1.3 or even 1.1.

## Line length

**45 to 75 characters per line, including spaces** (RUI). Going a bit wider than 75 can
work, but you are entering risky territory. On the web, `em` units are the easy way to hit
it: **20 to 35em**.

**PUI says 40 to 80.** Use the overlap, 45 to 75.

Too long and it is hard to gauge where a line starts and ends. Too short and the eye is
stressed by travelling back too often.

**Dealing with wider content** (RUI): if you mix paragraphs with images or large components,
still limit the **paragraph** width even when the content area must be wider for the other
elements. Different widths in one content area feels counterintuitive and almost always
looks more polished.

PUI's version: do not use the full page width for text. Keep line length in range and align
the text block left or centred within the page.

## Alignment

Full treatment in `ch04-layout-spacing.md`. The typography-specific points:

- **Left-align** by default. English (and most languages) reads left to right, in an
  F-shaped pattern, so the left edge is the anchor. (PUI, CT)
- **Do not centre long form text.** Centring works for headlines and short independent
  blocks. Beyond two or three lines it almost always looks better left-aligned. If one block
  in a centred set is too long, **rewrite it shorter**: it fixes the alignment and makes the
  design more consistent. (RUI, PUI, CT)
- **Do not justify long body text.** RUI allows it with hyphenation for print-mimicking
  layouts; **PUI says never**, because variable letter and word spacing creates rivers and
  hurts dyslexic and cognitively impaired readers. **Follow PUI.**
- **Baseline, not centre** for mixed sizes on one line. (RUI, PUI, CT)
- **Right-align numbers** in tables. (RUI, PUI, CT)
- **Avoid mixing alignments.** (PUI)

## Letter-spacing

**Trust the typeface designer and leave it alone** as a general rule (RUI, CT). Two
exceptions:

**Tightening headlines** (RUI, PUI). A family like Open Sans is built for legibility at
small sizes, so its default letter-spacing is wider than a headline family like Oswald. If
you use a text family at headline sizes, decrease the letter-spacing to mimic the condensed
look of a purpose-built headline face. **Decrease more as text gets bigger.** You probably
do not need this for display faces, which already have close letter-spacing.

**Do not try the reverse**: headline fonts rarely work at small sizes even with more
letter-spacing.

**Improving all-caps legibility** (RUI, PUI). Default letter-spacing is optimised for
sentence case, where lowercase letters vary a lot: some sit inside the x-height (n, v, e),
some have descenders (y, g, p), some have ascenders (b, f, t). All-caps text has no such
variety, every letter is the same height, so the default spacing makes it harder to read.
**Increase letter-spacing for all-caps.**

**Kerning** (CT): specifically the space between particular letter pairs, most needed when
capitals sit next to each other. Well-designed fonts rarely need major adjustment.

## Limit uppercase (PUI)

Unless you are shouting, there are few valid reasons. When reading, you recognise the
**shape** of a word; uppercase words all share the same rectangular shape, forcing you to
read letter by letter.

Acceptable use: **short labels**, to visually differentiate them from other text. Do it
properly: uppercase, **bold weight, small size, increased letter-spacing**. PUI's worked
example moves a category label from 18px regular with 0 letter-spacing to 14px bold with
2px letter-spacing, which is quieter and more legible at once.

## Not every link needs a colour (RUI)

A link inside a block of non-link text must stand out and look clickable. But in an
interface where almost everything is a link, the treatment designed to make links pop in
paragraph text becomes overbearing.

Emphasise most links more subtly: a heavier font weight or a darker colour. Some links do
not need emphasis at all: if a link is ancillary and off the main path, consider adding the
underline or colour change **only on hover**. It stays discoverable to anyone who tries,
without competing for attention.

**PUI's counterpoint, and the reconciliation:** for accessibility and consistency, coloured
**and** underlined is the safest treatment for text links, because it does not rely on
colour alone. But some components already look interactive without it: navigation menus,
cards, tabs. A card with an image and text inside a raised box has enough visual cues; the
conventional link treatment can be dropped there to simplify. **Rule: keep colour +
underline for links inside running text; drop it for components that carry their own
interactivity cues.**

## Avoid light grey and pure black text (PUI)

Light grey text looks soft and minimal and is not accessible. Always reach at least 4.5:1.

But do not overshoot: contrast that is too high also causes strain and fatigue. Avoid pure
black on white; use an accessible dark grey.
