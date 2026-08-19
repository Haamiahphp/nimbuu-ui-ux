# Ch12: Components and page anatomy

Source keys: **RUI** = Refactoring UI · **PUI** = Practical UI · **CT** = Creative Tim.
Mostly CT, which is the component catalogue of the three. Where CT's advice is a 2021
trend rather than a principle, it is flagged.

---

## Navigation (CT)

**Types:**

| Type | Notes |
|---|---|
| **Header menu** | The first navigation element. Simple, or with dropdowns. A down arrow tells people there are more categories |
| **Lateral menu** | Left or right side of the interface |
| **Footer menu** | Bottom of the page |
| **Breadcrumbs** | Necessary for small sites with more than two pages. They must be accurate, and the links must be highlighted enough to convey page hierarchy, or they confuse |
| **Tabs** | Bottom-of-screen navigation on mobile only. Reserve for the most important screens. **Maximum 5**; beyond that they get too small to tap |

**Avoid over-detailed navigation.** Prioritise the main pages. The interaction should be a
direct interchange, with a clean design and responsive compatibility.

## Navigation bar (CT)

Top navbar for websites, side navbar most often for dashboards.

- **Border radius above 6px** reads friendlier
- **Consistency**: a button inside the navbar should share the navbar's border radius
- **Icons** are optional and make it more intuitive. If you use them, **never give them the
  same colour as the text**. CT says 50 to 60% opacity; use a lower-contrast palette colour
  instead (see `ch11-images-icons.md`)
- **Margins**: links need room. Below 12px between links is confusing. If you cannot fit
  reasonable margins, prioritise and cut links. Surrounding margins must be **equal** for
  visual balance, and not below 16px
- **Height ≤80px**, so it does not compete with the header section
- Choose a style and use it on every page

## Headers / hero sections (CT)

The header is strategic: implemented well, it convinces people to stay. First-time visitors
scan rather than read, so the page must include what catches attention and satisfies them.
F-pattern and Z-pattern scanning apply here.

**Typography**: avoid too much text. **Title ≤10 words**, sized H1 on your type scale.
Description below it at H5 or H6. Respect the hierarchy.

**What a header may include** (not all at once; the header must not carry everything, and
each page's header has its own purpose):

- **Brand elements.** Logo and brand name are the must-have. Optionally slogan, company
  description or mission, product images, team photos
- **Call to action.** The button that sends people to the main thing: a product, item, or
  service
- **Search section.** If there are many categories, options, or products. Suits travel and
  booking sites
- **Subscription section.** Grows the database and keeps people updated. Do not spam
- **Social buttons.** Typically at the bottom of the page rather than the header
- **Download / buy buttons.** Puts the action one click away

**Styles**: background image (resolution must be right, may need a dark filter with opacity;
remember it is the first thing seen and should convey emotion), side image, carousel (more
content without tiring people), background video (check resolution), waves effect (smooth
transition to the next section), blur effect.

**Do not cover the entire viewport.** Showing part of the next section invites scrolling.

## Features sections (CT)

**Alignment:**

- **Centre** when descriptions are short, around two lines
- **Left** when descriptions run longer than two lines, so following the text is not hard

**Consistency**: when a few descriptions are much longer than the rest, rewrite them and
highlight the idea. (PUI's "similar text length across similar elements" is the same rule.)

**Content area**: avoid using the full width of the content area for the text.

**Details**: for short features of 4 to 5 words, replace classic bullets with checkmarks,
which add more value. Icons also fit and look clean.

**Styles**: simple (text only), with icons (most common; the icons must illustrate the text,
not confuse), with logos, with image or illustration, with links (make sure link contrast is
sufficient).

## Cards (CT)

Cards suit many sections and can hold images, descriptions, files, charts, and video.

- **Create visual hierarchy.** Main content at the top, sized from the type scale. White
  space and contrast separate the content areas that need separating
- **Control the content.** Only necessary information. Too much content makes a card
  unwieldy. If more text is unavoidable, frame it correctly
- **Integrate links carefully.** Several links inside a card undermine the card's own purpose
  of being a link. A single link is helpful to signal that more information exists
- **Calls to action.** Buttons in cards are expected; their functions must be obvious, and it
  must be clear which is primary and which is secondary
- **Image inside.** Margins above, left, and right must be equal. **The image's border radius
  must be smaller than the card's**
- **Image raised out of the card.** Same rules, but the text needs a few pixels more margin
  than the image, to avoid the optical illusion of misalignment
- **Responsive.** Cards scale down to any resolution because their squared shape fits any
  grid. For small screens, prefer vertical scrolling to horizontal swiping
- **Consistency.** If the content is not controlled, misalignment makes the page ugly.
  Consistent framing makes the information easy to read

**Styles**: blog card (consistent repeated structure, different images and font sizes to
mark the most essential elements), booking card (content only), profile card (avatar, name,
social links only; put the detail on the profile page), pricing card (buy button, price,
features, used consistently), background card (contrast must let the text stay visible),
card with a coloured shadow.

**PUI's card rule to remember**: containers are the strongest grouping cue and also the
heaviest. Do not put a card around every group. Check whether spacing, similarity, and
continuity already do the job. (See `ch04-layout-spacing.md`.)

## Content areas (CT)

Good content is good user experience. The **CUBI Experience Model** (Corey Stern) names four
components: **C**ontent, **U**ser goals, **B**usiness goals, **I**nteractions.

Content should be created **before, during, and beyond** a project, not just "first".

- **Typography**: present information through visual weight and hierarchy
- **Value**: clear words, an identifiable call to action, a value proposition. People should
  grasp brand voice, tone, and messaging quickly
- **Responsive**: limit content to the most important so it reads well on small devices
- **User needs**: meet expectations by focusing on what people actually need

**Specific areas:**

- **Image albums**: even with different image sizes, keep the same distance between them, and
  match them to each other so the section reads as organised
- **Text and image**: use line-height correctly (CT's example: 16px font, 26px line-height).
  Highlight the CTA with colours that pass the contrast test. The image's size must match the
  text
- **Articles**: create hierarchy with different sizes from the type scale, **at most 3 sizes**,
  with the appropriate line-height
- **Logos**: large companies' logos inspire confidence and credibility. Make them noticeable
  without over-focusing that area; the feature headings usually deserve more emphasis
- **Comments**: group the elements with proper spacing. Reduce icon focus with 50% opacity
  (prefer a lower-contrast colour). A "like" icon should be red **only in its active state**.
  Placing "Reply" on the right is more intuitive
- **Blog**: highlight titles. Long articles need proper paragraph structure; text blocks too
  close together are hard to read

## Teams sections (CT)

Display an image of the person, their name, position, social buttons, and optionally a
favourite quote.

- **Faces, not artistic images.** The point is to see the members. A photo showing a human
  face has more credibility than an artistic image open to interpretation
- **Contrast.** Images that dissolve into the background look bad. Use images with good
  contrast, or a soft shadow to outline the image, or a filter with enough opacity to keep
  detail visible
- **The name matters more than the position.** People came to read about the team, so the
  focus belongs on names

**Styles**: with description (keep it brief), with stats, with social buttons.

## Stats sections (CT)

Numbers presented playfully create a positive experience, and can speed up a buying decision.

- **Size**: this information is valuable, so avoid small text. H1, H2, or H3 from the scale
- **White space**: numbers need room to breathe

**Styles**: with gradient (a gradient over the text is more enticing), with icons (decorative
only; **do not use icons instead of titles**, people should understand the stat without
reading the description), with growth (shows historical growth).

## Charts (CT)

Most common dashboard component. Their design must be understandable without extra
explanation.

- **Readable.** People must read the information without hunting for explanations. Avoid
  abstract, fancy charts; usefulness is the point
- **Sortable.** For bar and column charts, allow ascending and descending sort
- **Useful details.** Tooltips on hover can add value, but **never as a substitute for
  essential elements** in the graph
- **Keep away from 3D.** Trendy is not suitable here
- **Grid lines** keep the connection between the data and the axis, letting the eye pick out
  the areas of interest
- **No lorem ipsum.** Build charts for real situations; placeholder data makes it hard for the
  developer to structure what you intended
- **Legend.** Useful once there are more than two series
- **Colours.** Easily distinguishable, with proper contrast, used to differentiate the data

**RUI's rule applies here too**: do not rely on colour alone to distinguish trend lines. Use
contrast (light vs. dark), which colour-blind users can read.

## Tables (CT, RUI, PUI)

**Styles:**

| Style | Use |
|---|---|
| **Simple** | Horizontal lines only. Most common and easiest to read |
| **Zebra stripes** | Alternate row backgrounds. Appropriate for data-heavy tables; helps the eye follow a row |
| **Grid lines** | Horizontal and vertical. Only for tables with a lot of information, and use rarely: heavy data tables are hard to follow. Consider splitting into two tables |

**Alignment:**

- **Left-align textual data.** The eye reads left to right
- **Right-align numeric data.** The only way to compare numbers effectively
- **Centre-align icons and badges**, since they are about the same size

**Line-height**: avoid condensed rows even with lots of data; small white space inhibits the
reader. **Use pagination** rather than putting everything on one page.

**Functions**: a filter so people can view only what they are looking for; sorting via an
arrow in the header; a search input.

**RUI's addition, think outside the box**: a table does not need one column per data point.
If a column does not need to be sortable, **combine it with a related column** and introduce
hierarchy inside the cell. Table content does not have to be plain text either; add images or
colour to enrich the data.

## Maps (CT)

**Styles**: Google Maps (complex, easy to find restaurants, streets, hotels, landmarks) or a
**vector map** (simpler, less detailed, focused only on the areas of interest, fits minimal
designs).

- **Typography**: text is about 70% of a map, so choose the typeface carefully. It must be
  easy to read, with no special effects
- **Avoid information density.** Focus strictly on what is being sought
- **Light and dark variants.** Match the user's theme; showing the light version by day and
  allowing a switch to dark is user-friendly

## Widgets (CT)

Card-like elements with several active functions, inside an application or dashboard.

- **Easy to read and understand.** They are small, so the information must be graspable
  quickly
- **Applicable.** Relevant to the user, usually something they check daily. Avoid text that is
  too long or images that are too large
- **Customisable.** They contain information the user chose, so they must be easy to modify.
  Add settings
- **Size**: small, medium, large. Choose by content; do not pick wide if the content fits a
  small widget. The focus belongs on the content

**Common styles**: with icons, with calendar, with timeline, with chart, with to-do list,
with music player.

## FAQ sections (CT)

Common questions in a scannable list. Reduces support load, improves navigation, and helps
SEO.

- **Line-height.** The section is text-heavy, so font size and line-height must be right
- **White space.** Proper distance between questions helps people read the headings
- **Separating lines.** Not always used, but they frame the text and highlight the question
- **Icons.** An icon here has an active function: it tells people the area is expandable

**PUI's related point**: the accordion is a common design pattern (Jakob's Law), turning
sections of content into a scannable list so people can view what they need and ignore the
rest. **Do not label the expander "Show more"**; use a descriptive label that survives being
read out of context.

## Contact pages (CT)

One of the most visited pages, because it is the only one that connects people to whoever is
responsible for the site.

- **Offer as many contact options as possible**: address, telephone, official email
- **Contact form**: must contain everything needed to send a message and be contacted back
- **Too many fields overwhelm people and cause abandonment.** Consider carefully what you
  actually need at first contact
- **Terms and conditions**: if personal data will be processed, let people read the terms and
  decide

## Footers (CT)

If someone scrolls the whole homepage without finding what they want, the footer is the last
chance.

- **Simple**: links to the main pages, in order, with appropriate spacing. Too little space
  and people get confused and miss important links. Create hierarchy with different fonts
- **Copyright**: current year plus the symbol. A small detail that helps against plagiarism
- **Social buttons**: some designers avoid them fearing people leave and do not come back;
  the connection is still worth having
- **Subscribe**: someone who has read the whole site and reached the footer is interested.
  Provide a call to action
- **Settings**: country-specific settings, such as currency on an e-commerce site
- **Company mission**: the footer is a good place for logo, mission, and values
- **Latest articles**: if the site does content marketing, publish the latest posts here

## Sidebars (CT)

Essential to navigation, most often in dashboards. Usually on the left, on the right for
right-to-left readers.

- **Important links only.** It works like an open menu, so display main pages and nest the
  secondary ones inside them
- **Multi-level dropdown** for complex sites. Create a correct hierarchy that does not
  confuse, and add an icon signalling that a link expands
- **Responsive**: resizable by screen, collapsible and expandable so people can widen the
  content area
- **Logo** in the first section, usually also functioning as the link to the main page
- **Appropriate icons** speed up visual scanning. Do not over-focus them: use a lighter colour
  (CT says 60 to 70% opacity; prefer a lower-contrast palette colour). **Icons aligned to the
  margin** to create consistent space
- **Active link** must be indicated, so people know where they are
- **Group links** into structured groups. The structure creates hierarchy and is easier to read
- **Padding**: even for one or two-word links, avoid small padding
- **Light and dark**: if the dashboard has a dark version, adapt the sidebar

## Timelines (CT)

Indicates a history of activities on a chronological axis: stages a project, product, or user
has gone through or will go through.

- **Structure**: the axis, and each step with a date, title, and description. Add icons and
  badges depending on complexity
- **Padding**: avoid slight padding; it makes steps hard to identify
- **Simple** if you do not have many details: clean and easy to understand
- **Badges** act as labels, helping people follow structured steps by shared characteristics

## Reviews and testimonials (CT)

Feedback from existing users has a substantial impact on new ones, and a review section adds
veracity.

**Reviews:**

- Star icons, usually 5, are the understood convention
- **Do not colour ratings differently by grade.** Be consistent and use one colour. People
  already understand that 5 stars is excellent and 1 or 2 is not
- **Prepare a design version for people who do not attach a profile picture**

**Testimonials** are longer, more personal feedback. Give credit for the effort: use quotation
marks and italics. You can drop the italics; **the quotes are essential**, and large quote
marks create a distinctive visual effect.

If the person represents a large company, **use the company logo**. It makes the testimonial
feel official and increases its impact.

## Sign up / sign in (CT)

**Sign up**: two routes, social login (Facebook, Google, GitHub) or the classic form with
name, email, and password. Because personal data will be processed, present the terms and
conditions with a checkbox. If they already have an account, link to sign in.

**Sign in**: email and password. Offer a "Remember me" checkbox or toggle. Link to sign up,
because people reach this page without an account.

**PUI's related rules**: do not disable the submit button; validate on submit; you can skip
required-field markers on short familiar forms like a login.

## Policy pages (CT)

They contain a lot of information, so write simply and understandably.

Add a menu of the essential section titles ("Cookies", "License"). Make it a **dynamic
menu**: clicking a title scrolls to that section and the menu highlights the section currently
being read. Anchor links in the titles.

## Think outside the box (RUI)

A closing counterweight to this whole chapter.

Most people carry preconceptions about how a component must look. Being conditioned to think
there is one way does not make it true.

- A **dropdown** is just a floating box on the screen. It does not have to be a boring list
  of links: break it into sections, use multiple columns, add supporting text or colourful
  icons
- A **table** does not need one column per data point (see the table section above)
- **Radio buttons** do not have to be a stack of labels with circles. If a set of radios is an
  important part of the UI, try **selectable cards** instead

Do not let existing beliefs hold the design back. Constraints are powerful, and sometimes a
bit of freedom is what takes an interface to the next level.

**But respect Jakob's Law** (PUI): innovate where it counts, on your product's unique selling
point. Everywhere else, conventional patterns are cheaper and safer. And if you do modify a
familiar control, keep its iconic elements (the radio circle, the checkbox tick) so people can
connect it to what they know.
