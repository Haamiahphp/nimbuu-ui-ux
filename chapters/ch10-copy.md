# Ch10: Interface copy

Source keys: **RUI** = Refactoring UI · **PUI** = Practical UI · **CT** = Creative Tim.
Almost entirely PUI; this is the chapter the other two books do not have.

---

Words are everywhere in an interface, and choosing the right ones is as important as, if not
more important than, choosing the right colour or typeface (RUI). Language is also one of
the main determinants of a design's personality: a less personal tone reads official and
professional, friendlier and more casual language makes a product feel friendlier.

## Be concise (PUI)

Every element must earn its place, especially the words. More words do not produce more
communication, because people do not read large blocks of text. **If a word can be removed
without losing information or hurting usability, remove it.**

Guidelines:

- Avoid unneeded words: "actually", "basically", "really", "truthfully", "quite"
- Avoid short joining words where possible: "a", "an", "the"
- Avoid introductory phrases: "would you like to", "in order to", "when it comes to",
  "are you sure", "there are", "it is"
- Use shorter words when they convey the same message
- **Keep sentences under 20 words.** People lose focus in long comma-heavy sentences

PUI's before/after:

> "Would you like to save the article? / Don't worry, you'll still be able to publish it at a
> later date. You can always find saved articles in your library. / [Yes, save the article]
> [Cancel]"

becomes

> "Save article? / Save the article to your library to publish later / [Save article] [Cancel]"

## Use sentence case (PUI)

Only the first word and proper nouns are capitalised: "This is sentence case". Simple, easy
to read, grammatically correct.

**Title case** capitalises all words except minor ones: "This Is Title Case". It is
conventional for book and article titles and is frequently misused, because its rules are
complex and not universally standardised. It is also **harder to read**: the capital at the
start of each word interrupts scanning, because the mind expects lowercase and an uppercase
letter confuses it. That is unnecessary cognitive load.

## Use plain and simple language (PUI)

Many people have trouble reading, and some have cognitive impairments. Keep language simple
and conversational.

- Imagine you are talking to a 6th grade student unfamiliar with the topic
- **Avoid jargon**: specialised or technical language only some groups understand
- **Avoid slang**: very informal language shared inside a social group
- Choose short, simple words over long, complex ones
- Use contractions to sound natural: who's, they're, you're

PUI's before/after: "Custom domains are the bee's knees for brands / Look slick and help
your customers locate you online by executing a custom domain / [Beam me up!] [Huh?]"
becomes "Strengthen your brand with a custom domain / Look professional and help your
customers find you online by adding a custom domain / [Add domain] [Learn more]".

## Front-load text (PUI)

Put the important information at the **start**. People scan down a page from left to right,
so the key information or benefit at the front of headings, lists, and links gets value to
them faster.

| Rear-loaded | Front-loaded |
|---|---|
| Subscribe to my newsletter **to learn UI design** | **Learn UI design** by subscribing to my newsletter |
| Sign up today **for 30% off** | **30% off** if you sign up today |
| You should read these **5 UI design eBooks** | **5 UI design eBooks** you should read |

## Use the inverted pyramid (PUI)

The same idea applied to larger pieces of text. Most important information first, then
supporting information, then smaller background details.

Why it works for interface text:

- It gets to the point quickly, so people understand and decide faster
- People who skim only the first sentence still get the main point
- The extra detail is there for whoever needs it

PUI's worked example: the most important information sits in the **heading**, so most people
finish the task without reading anything else; supporting information sits under the
heading; background details move to a separate screen, because they are less important and
would add complexity.

## Limit abbreviations and acronyms (PUI)

An abbreviation shortens a word ("dept."). An acronym is built from initials ("COB").

They save space and **make people think**, which raises cognitive load.

- "The ETA of the dept. manager is COB tomorrow" is unclear to many
- Expanding on first use is better: "The ETA (estimated time of arrival) of the dept.
  manager is COB (close of business) tomorrow"
- Removing them entirely is best: "The estimated time of arrival of the department manager
  is close of business tomorrow". Longer, clearer, faster to understand

Form labels: "Apt. no." becomes "Apartment number".

## Limit UPPERCASE (PUI)

Unless you are shouting, there are few valid reasons. IT'S LOUD AND DIFFICULT TO READ.

When reading, you recognise a word by its **shape**. Uppercase words all share the same
rectangular shape, so you are forced to read letter by letter.

**Acceptable use: short labels**, to differentiate them from surrounding text. Do it
properly: **bold weight, small size, increased letter-spacing**. PUI's example moves a
category label from 18px regular at 0 letter-spacing to 14px bold at 2px letter-spacing.

## Break up content with descriptive headings and bullets (PUI)

Break large pieces of information into smaller ones. Highlight key information with headings
so people can scan and understand the structure.

**Headings must be descriptive and carry the key point**, for two reasons:

- Many people scan and never read the supporting text
- **Headings must make sense out of context**, because screen reader users often listen to a
  list of all headings on a page and jump to what they want

Vague → descriptive: "Location" becomes "Beautiful waterfront location"; "Check-in" becomes
"Fast check-in experience"; "Parking" becomes "Free secure parking".

## Avoid "my" on form labels (PUI)

"My" is confusing. Think of the interface as a person talking to the user: a field labelled
"my email address" refers to the **interface's** email address, not theirs.

"Your" is clearer but unnecessary in most cases. Keep it simple and avoid both. It also
declutters.

Using "my" and "your" inconsistently across an interface is worse than either.

## Use vocabulary consistently (PUI)

Use the same word for the same thing everywhere. If the product page button says "add to
cart" and the icon in the header is labelled "bag", that is a conflict.

Common inconsistent pairs to standardise on one of:

- Publish / post
- Sign up / register
- Log in / sign in
- Delete / remove
- Subscribe / join

## Use numerals (PUI)

Use `245`, not "two hundred and forty five".

- Numerals are easier to scan, because their shape differs from letters
- They are quicker to read and understand
- People looking for a figure expect it in numerical form
- It is far more concise

**Format consistently.** Use commas: `1,000`, not `1000`.

**Simplify very large numbers** with numerals plus words: "1 billion", not "1,000,000,000".
It saves people counting digits and lowers cognitive load.

## Avoid full stops where possible (PUI)

Most interface text is short enough that commas and full stops are unnecessary. **Do not add
a full stop unless the text forms a full sentence with commas.**

It is a tiny detail and removing them simplifies the interface. **If you have multiple
similar elements next to each other, use full stops consistently across all of them.**

## Ensure similar elements have similar text length (PUI)

If several blocks of text sit in a row, try to make them the same length. The more elements
that align with each other, the more organised and simple the interface looks, and the
faster it is to understand.

CT's version, for feature sections: when a description is too long, rewrite it and highlight
the idea rather than letting one column run past the others.

## Text links must describe their destination (PUI)

A link takes you somewhere, so it must say where. Generic text ("learn more", "read more",
"click here") is a problem because:

- Pages with non-descriptive links are harder to scan; you must read the surrounding text
  for context, which is far harder for screen reader users
- **Screen reader users often listen to a list of all links on a page** to jump around. If
  links are not descriptive, the list is meaningless

Three "Learn more" links in a row also imply they go to the same page. Replace them with
"Explore templates", "Email marketing features", "How affiliates work". Or **remove the link
and make the heading itself the link.**

**"Click here" is worse:** it is inaccessible and hard to scan; it is unnecessary to explain
how a link works; and "click" is wrong for anyone on a phone, keyboard, or voice control.
Use the destination page name.

## Copy and design personality (RUI)

Language is one of the concrete factors that determines a design's personality, alongside
font choice, colour, and border radius. Words are everywhere in a UI, and picking the right
ones matters as much as any visual decision.
