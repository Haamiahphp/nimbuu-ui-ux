# Ch08: Forms

Source keys: **RUI** = Refactoring UI · **PUI** = Practical UI · **CT** = Creative Tim.
This chapter is almost entirely PUI, which is the most rigorous of the three on forms.

---

## Single column, labels on top (PUI)

**Stack forms in a single column.** Multi-column forms save space and cost more than they
save:

- More efficient to complete: a consistent downward momentum lowers interaction cost
- Lower cognitive load: no deciding which field is next, you just move down in a straight
  line
- Fewer missed fields: there is only one path, and **screen magnifier users see only part
  of the screen and routinely miss a second column**

**Stack labels on top of inputs**, not to the left, for the same reasons. Left-side labels
create a zig-zag: the eye focuses on the label, then moves to the input, and if you forget
the label you go back. Right-aligning the labels reduces that travel but creates a jagged
left edge that is harder to scan, and it breaks on small screens or with long labels.

**Stack checkboxes and radio buttons vertically** too. It also separates the options clearly
so the wrong one is not picked by accident.

**The height objection.** Yes, a single column is taller, and that may deter some people.
The pros far outweigh it. Two mitigations:

- **Short related fields can sit side by side** (expiry date and CVC is the canonical case).
  They are small enough to stay inside the single column's bounds, so they avoid most of the
  multi-column problems.
- **If length is hurting completion, break the form into steps.**

## Minimise the number of fields (PUI)

Only ask for what is essential to providing the product or service. Do you really need
gender identity, sexual orientation, or relationship status? If you do, say why you need it.

More fields means: a higher chance the form is abandoned, more work for the person, more
mistakes, and more development time.

## Required and optional fields (PUI)

**Mark both.** This is safest, especially for people with cognitive disabilities, and
marking both is an accessibility requirement for screen reader users anyway.

- **Required**: an asterisk `*`, or the word "required"
- **Optional**: the word "optional"

**Why not "all fields required unless marked optional"?** Because instructions at the top of
a form get skipped while scanning, leaving people guessing.

**Asterisk vs. the word "required":**

- The **asterisk** is concise and familiar. You still include the instruction line at the
  top, but it matters less if people miss it, because most know what `*` means. **Do not
  colour asterisks red**, red means error.
- The **word "required"** is crystal clear and needs no instruction line at all. It adds
  clutter and removes the residual risk. Safest.

**When you can skip marking required fields**, to reduce clutter:

- You have no optional fields anywhere in the product
- Short familiar forms: a single-field newsletter subscription, a login. It is understood
  that those fields are required
- One question per screen, with a clear explanation of why you are asking
- Usability testing says you do not need it

**Avoid optional fields entirely by using opt-ins.** Instead of an optional mobile number
field labelled "to receive updates via text message", ask with a **checkbox** whether they
want text updates, and reveal a **required** mobile field only if they do. Progressive
disclosure makes the form faster for everyone who is not interested.

## Field width (PUI)

**Match field width to the intended input.** The width sets the expectation for how much
information is wanted. A wide field for a small value raises cognitive load and causes
confusion.

Do not set all fields to the same width just because it looks tidy. An Australian postcode
is 4 digits, so the field should fit 4 digits. If length varies, size for the most common
case, or the longest where possible.

## Conventional styles (PUI, Jakob's Law)

**Stick with conventional form field styles.** Unconventional ones make it unclear where
the answer goes. PUI's failing example: labels placed *inside* the fields, so the fields
already look filled, making it impossible to tell filled from empty.

If you want to modify field styles, **keep the iconic elements** so people can connect your
version to the one they know:

- Input: a label, a rectangle, and (optionally) a placeholder
- Dropdown: an input with a chevron
- Radio buttons: **the circle on the left of the label** (this is what says "pick one")
- Checkboxes: **the square with a tick**

PUI's failing example: radio buttons redesigned as large tappable boxes with no circles. The
target area improved and the behaviour became unreadable. Can multiple be selected? Do they
link somewhere? Keep the circle.

**CT's structural note**: inputs can be outlined or underlined. Underlined is a Material
Design pattern, less common, arguably more attractive. Rounded corners are the most common.
Icons inside text fields make completion more intuitive.

## Hints and placeholders (PUI)

**A hint (helper text) goes ABOVE the field, not below.** Two reasons:

1. It helps people avoid errors and keeps downward momentum. If a password must be at least
   6 characters, tell them **before** they fill the field, not after.
2. **The space below a field gets covered** by autofill menus and on-screen keyboards, so a
   hint placed there is hidden exactly when it is needed.

Do not hide critical hints in tooltips. If information is critical to completing a field,
make it visible.

**Never use placeholder text instead of a label:**

- The placeholder disappears once typing starts, so people forget what the field was for
- Fields with placeholder text look pre-filled and get skipped
- Placeholder contrast is almost always inaccessible, because it is light by design

**Label rules:**

- Always show a short label **above** the field
- Add a hint under the label if more is needed
- Avoid placeholder text in most cases; there is usually no need for it
- Avoid instructional verbs. "Enter email here" and "Type your email" are unnecessary; the
  input field already implies it. Just "Email"

**The reasonable exception:** placeholder text on a single field like a search box is fine,
as long as its contrast reaches 4.5:1 and the field has an accessible label for screen
readers.

**Note the conflict with CT**, which recommends example placeholder text as a way to speed
up completion, and calls placeholders "very helpful" on contact forms. Follow PUI: a label
always, a placeholder only in addition and only if it passes contrast.

## Ensure form field borders are high contrast (PUI)

**One of the most common UI design mistakes.** Light borders look nice and disappear for
someone with a vision impairment, or a sighted person outdoors on a sunny day.

**Form field borders must reach at least 3:1.** The border is the distinctive detail that
separates a field from everything else; without it, it is unclear how to interact with it at
all.

**The same rule applies to every non-decorative interface element**: buttons, toggle
switches, steppers, checkboxes, radio buttons. If an element is not purely decorative, it
needs enough contrast to make clear what it does and how it works.

## Label proximity (PUI)

**Labels must be close to their fields.** It is very common for the gap between a label and
its input to be as large as the gap between form groups, which makes it unclear which label
belongs to which field.

PUI's worked fix: 16pt / 16pt (ambiguous) becomes 4pt between label and input and 32pt
between groups. Beyond disambiguation, close labels mean the eye focuses **once** per field
instead of twice, which lowers interaction cost.

This is the same rule as RUI's "avoid ambiguous spacing", applied to forms.

## Choosing controls

| Situation | Use | Why (PUI) |
|---|---|---|
| ~10 options or fewer | **Radio buttons**, not a dropdown | Dropdowns have high interaction cost (multiple precise interactions, hard with motor impairments), can be mistaken as filled and skipped, and hide their options so they cannot be scanned. Radios take one interaction and are always visible and comparable. Use a dropdown only when space is genuinely a priority |
| Long list, people know what they want | **Autocomplete** (predictive search) | Much faster than scrolling a long dropdown. Country of birth is the canonical case |
| Long list, people need to browse | **Split into multiple fields** | Occupation dropdowns are enormous; split into "industry" then "occupation" |
| Small numeric changes | **Stepper**, not a dropdown | One button press or direct typing. PUI's guest-count example: 6 clicks + 3 scrolls with dropdowns becomes 4 clicks with steppers |
| Large numeric changes | **Not a stepper** | Interaction cost would be too high |
| Two options, submit required | **Checkbox** | Takes effect on submit. Label describes what happens when checked |
| Two options, immediate effect | **Toggle switch** | Takes effect immediately, no submit. Label describes what happens when on |
| More than 4 items | Dropdown is reasonable (CT) | CT's threshold; PUI's ~10 threshold is the better guide |

**Autocomplete tips (PUI):**

- Keep suggestions to around 10 or fewer, to avoid choice paralysis
- Highlight the **differences between suggestions** rather than the characters typed, so
  people can tell them apart faster

**Stepper tips (PUI):**

- Buttons at least 48pt × 48pt
- Place buttons **horizontally**, not vertically. More space between them, lower risk of
  hitting the wrong one
- Use **+ / −**, not up/down arrows or chevrons, so steppers are not confused with dropdowns
  or accordions

**Toggle tip (CT):** do not put the words "ON" and "OFF" inside the toggle graphic; it makes
the current state harder to decode. Use a contrasting colour to denote state.

**Checkbox phrasing (PUI):** use **positive phrasing**. Describe what happens when it is
selected, not what will not happen. Test it by replacing the checked box with "yes":
"Yes, don't allow automatic updates" is broken; "Yes, allow automatic updates" is fine.

## Long forms (PUI)

**Break long forms into steps.** It lowers cognitive load, reduces mistakes, and improves
completion, because people focus on one thing at a time.

- Tell people **how long it will take and what they will need** before they start
- Group into **few steps of several related questions**, not many steps of one. A 30-question
  survey becomes 6 steps of 5, not 30 steps of 1, because 30 steps raises interaction cost
- **Order questions easiest to hardest**, so people get early wins
- **Indicate progress.** Motivation rises as the goal approaches (Goal-Gradient Effect)
- **Let people check and change inputs before confirming.** After confirming, show a
  confirmation message and say what happens next

**If you cannot split the form, group related fields under headings.** Grouping makes it
seem less overwhelming and easier to complete. PUI's example: an ungrouped registration form
becomes "Postal address" and "Contact details".

**CT's version of the same advice**: a long wall of inputs makes people abandon the form;
divide the inputs into categories, and the categories into steps.

## Validation (PUI)

**Validate on submit, not inline as people type.** Live validation sounds clever and in
practice is distracting and confusing: an error after a single typed letter is the classic
failure.

Keep it simple and show errors when people expect them. It sounds boring; it is how forms
were originally designed and it still works.

**Error design guidelines:**

- Show a **summary list of error links at the top of the form**, each focusing the invalid
  field when selected
- Show error messages **above** form fields, never below, so autofill menus and on-screen
  keyboards cannot cover them
- Use red **and an icon**, for colour-blind users. Never rely on colour alone

**When inline validation IS helpful:**

- Setting a password, to check complexity requirements as they type
- Writing a message with a character limit
- Creating a username, to check availability

## Error messages (PUI, CT)

An error message must say that a problem occurred, **why**, and **how to move forward**.

- **Never blame the user.** Be positive and helpful
- **Be concise.** Cut "please", "sorry", "oops"
- **Do not talk like a robot.** Clear, conversational, no technical jargon
- **Make headings and buttons descriptive** so people do not have to read the supporting text

PUI's before/after:

> "Oops, something went wrong! / Your payment wasn't successful as an error occurred / [Ok]"

becomes

> "Payment failed / Update your payment details and try again / [Update payment details]"

CT's version: do not just say something is wrong; say specifically what is wrong and how to
fix it.

## Input states (CT)

Text fields must change appearance in response to interaction, and feedback tells people
what the result was. That includes an error message ("Please enter a valid email address")
or a success icon confirming the field is correct.

## Contact forms (CT)

Forms with too many fields overwhelm people and cause abandonment. Consider carefully what
you genuinely need at first contact.

If the company will process personal data, let people read the terms and decide for
themselves before submitting.

## Wizards (CT)

A wizard is a form that guides someone through required steps toward a goal. Its purpose is
to reduce errors by enforcing an order. Common in onboarding.

- **Show where they are** in the process: numbered steps or a highlighted path
- **Fewer than 2 stages: you do not need a wizard. More than 10: streamline them**
- **Include next and previous buttons.** Do not write the step name in them; "previous" and
  "next" are clear enough. Only allow advancing once the compulsory inputs of the stage are
  done
- **Explain the purpose of each set of inputs**, so people can complete them successfully
- **Limit access** to other areas of the site during the wizard, so people can focus
