# Ch13: Finishing touches

Source keys: **RUI** = Refactoring UI · **PUI** = Practical UI · **CT** = Creative Tim.
Almost entirely RUI. **Only reach for this chapter after hierarchy, spacing, contrast, and
type are already right.** Polish applied to a broken hierarchy makes things worse.

---

## Supercharge the defaults (RUI)

You do not always need new elements to add flair. Liven up what is already there.

- **Bulleted list** → replace the bullets with icons. Checkmarks and arrows are good generic
  choices; something specific to the content is better, like a padlock for a list of security
  features
- **Testimonial** → promote the quote marks into visual elements by increasing their size and
  changing their colour
- **Links** → something simple, like a colour and weight change, or something fancy, like a
  thick colourful custom underline that partially overlaps the text
- **Checkboxes and radio buttons** → custom versions. Just using a brand colour for the
  selected state instead of the browser default is often enough to take something from boring
  to polished

**CT's overlapping advice**: for short 4 to 5 word features, replace classic bullets with
checkmarks.

## Add colour with accent borders (RUI)

If you are not a graphic designer, the cheapest way to add visual flair is a colourful accent
border on parts of the interface that feel bland.

Places it works:

- Across the top of a card
- To highlight the active navigation item
- Along the side of an alert message
- As a short accent underneath a headline
- Across the top of the entire layout

It takes no graphic design talent to add a coloured rectangle, and it goes a long way toward
making something feel designed.

**Constraint from PUI**: if you use the brand colour for interactivity, do not spend it on a
purely decorative accent, or it stops meaning "interactive". Use a decorative colour from
your palette instead. See `ch05-colour.md`.

## Decorate your backgrounds (RUI)

Even with good hierarchy, spacing, and typography, a design can still feel plain. Break up
the monotony by adding interest to a few backgrounds.

**Change the background colour.** Works for emphasising an individual panel and for
distinguishing whole page sections. For a more energetic look, use a slight gradient: **two
hues no more than about 30° apart.**

**Use a repeating pattern.** A subtle repeatable pattern (Hero Patterns is RUI's reference).
You do not have to repeat it across the entire background; a pattern designed to repeat along
a single edge can look great. **Keep the contrast between background and pattern low** so
readability survives.

**Add a simple shape or illustration.** Instead of decorating the whole background, place one
or two graphics in specific positions: simple geometric shapes, small chunks of a repeatable
pattern, or something more complex like a simplified world map. **Keep the contrast low** so
nothing interferes with the content.

**PUI's constraint**: decorative styles that convey no meaning do not need to meet contrast
requirements, but anything sitting on top of them still does. Test text over the decoration.

## Do not overlook empty states (RUI)

Full treatment in `ch11-images-icons.md`. The short version: if the feature depends on
user-generated content, the empty state is the first thing a new user sees. Incorporate an
image or illustration, emphasise the call to action, and hide supporting UI (tabs, filters)
that does nothing until content exists.

## Use fewer borders (RUI)

When you need separation between two elements, resist reaching for a border immediately.
Borders work, and too many of them make a design busy and cluttered.

Three alternatives:

1. **Use a box shadow.** It outlines an element the way a border would, more subtly. Works
   best when the element is a different colour from the background
2. **Use two different background colours.** Slightly different backgrounds on adjacent
   elements are usually all you need. If you already have different backgrounds **and** a
   border, try removing the border
3. **Add extra spacing.** The most direct way to create separation is to increase the
   separation. Spacing groups apart creates distinction without introducing any new UI at all

**PUI's overlapping rule**: try to avoid containers for every group. Look for opportunities to
use proximity, similarity, and continuity instead, which are subtler and produce a simpler
design. See `ch04-layout-spacing.md`.

**PUI's constraint**: this applies to **decorative** borders. **Non-decorative borders, the
ones that identify an interface element (a form field outline, a secondary button's edge),
must stay and must reach 3:1.**

## Think outside the box (RUI)

See `ch12-components.md` for the full treatment: dropdowns do not have to be lists of links,
tables do not need one column per data point, radio buttons can be selectable cards.

The rule and its counterweight: do not let existing beliefs hold the design back, but respect
Jakob's Law and keep the iconic elements of any control you modify.

## Choose a personality (RUI)

Personality sounds abstract and handwavy; it is determined by a few concrete factors.

| Factor | Effect |
|---|---|
| **Font choice** | Serif → elegant, classic. Rounded sans → playful. Neutral sans → plain, lets other elements carry the personality |
| **Colour** | There is science on colour psychology, and in practice you mostly need to pay attention to how colours feel to you. Blue is safe and familiar and nobody complains about it. Gold can say expensive and sophisticated. Pink is more fun and less serious |
| **Border radius** | Small radius: neutral. Large radius: playful. No radius: serious, formal. **Whatever you choose, stay consistent** |
| **Language** | Not a visual technique, and it has a massive influence. Less personal tone reads official and professional; friendlier, more casual language makes a site feel friendlier |

**Deciding what you actually want.** Often you will just have a gut feeling. If not, look at
other sites used by the people you want to reach. If they are mostly serious business, maybe
that is how yours should look. If they are playful, maybe that is a better direction. **Do
not borrow too much from direct competitors**, or you look like a second-rate version of
something else.

**PUI's constraint on colour psychology**: it is not universal. Meaning varies by culture, by
personal experience, by kind of colour blindness, by surrounding colours, and by which tint
you use. Use it as a loose guideline, test it, and remember that some colours (red especially)
already carry system meaning. See `ch05-colour.md`.

## Levelling up (RUI)

Two habits that keep compounding after the book ends.

**Look for decisions you would not have made.** Whenever you find a design you really like,
ask: did the designer do anything here I would never have thought to do? Inverting the
background colour on a datepicker. Positioning a button **inside** a text input rather than
outside it. Using two different colours in one headline. Paying attention to these
unintuitive decisions is how you discover ideas you can apply yourself.

**Rebuild your favourite interfaces from scratch, without peeking at devtools.** Working out
why your version looks different from the original is how you discover tricks on your own:
reduce line-height for headings, add letter-spacing to uppercase text, combine multiple
shadows. Studying work that inspires you with a careful eye keeps producing new tricks for
years.
