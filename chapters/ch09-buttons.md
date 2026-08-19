# Ch09: Buttons and actions

Source keys: **RUI** = Refactoring UI · **PUI** = Practical UI · **CT** = Creative Tim.

---

## Three button weights (PUI)

Most interfaces need exactly three, indicating the importance of actions. You may also need
smaller or larger sizes depending on interface complexity.

| Weight | Style | Use |
|---|---|---|
| **Primary** | Rectangle with rounded corners, **solid fill of the primary action colour, white text** | The single most important action |
| **Secondary** | **Unfilled rectangle with a border**, rounded corners. Action colour for text and border | Less important actions, or several actions of equal importance |
| **Tertiary** | **Clear, underlined text** that looks like a text link. Action colour | Least important actions, multiple actions, destructive actions you want to hold back |

The reasons behind these specific styles:

- **Secondary must not use a solid fill of another colour**, because it will conflict with
  the primary button, especially for colour-blind users
- **Secondary must not be light grey** (fill or outline), because it reads as disabled
- **Tertiary must be underlined**, so colour-blind users can tell it is interactive

RUI's version of the same hierarchy: primary should be obvious (solid, high contrast),
secondary clear but not prominent (outline or lower-contrast fill), tertiary discoverable
but unobtrusive (styled like links).

## Button design guidelines (PUI)

Derived from the nine failure cases below:

- Buttons must have a **clear visual hierarchy that does not depend on colour alone**
- **Button shape contrast ≥3:1**, so vision-impaired users can identify it as interactive
- **Button text contrast ≥4.5:1** (WCAG 2.1 AA)
- If two buttons have **identical styles**, the contrast **between them** must be ≥3:1
- **Target area ≥48pt × 48pt**
- **≥16pt between buttons**, so people do not hit the wrong one

## Nine common button design mistakes (PUI)

Each is a real risk, not a stylistic preference.

1. **Secondary button fill under 3:1 against the background.** Too low to communicate the
   button's shape to a vision-impaired user. The counterargument (the fill is decorative)
   fails: without the fill, the secondary button is plain blue text with colour as its only
   interactivity cue. Fix: add a high-contrast border.
2. **Light grey secondary button.** Disabled buttons are commonly light grey, so this reads
   as unavailable. Avoid light grey buttons.
3. **Primary and secondary with similar visual weight.** Three failures at once: the
   hierarchy breaks so it is unclear which action matters; colour becomes the only
   difference, so colour-blind users cannot tell them apart; and the contrast between them
   is under 3:1, so vision-impaired users cannot either.
4. **Similar style + low contrast + light grey secondary.** Same as 3, plus the disabled
   look, plus secondary text under 4.5:1.
5. **Buttons distinguished only by contrast, and that contrast under 3:1.** Hierarchy must
   not rely on colour.
6. **Same as 5, plus a tertiary button whose border is under 3:1.** A border that identifies
   an element as interactive must reach 3:1.
7. **Tertiary button distinguished only by colour.** Colour-blind users cannot separate it
   from plain text. Context, position, and proximity to other buttons help, but the risk
   remains. Underline it.
8. **Primary and secondary with different shapes.** Every detail needs a logical purpose.
   Why are the shapes different? Do they behave differently? Elements that function the same
   should look the same.
9. **Unclear hierarchy plus secondary background under 3:1.** The whole point of three
   weights is to communicate importance so people can decide. If primary and secondary carry
   the same weight, they communicate nothing.

## Use a single primary button (PUI)

The purpose of a primary button is to highlight the **single** most important action, so
people know what to do next.

- **If there is no single most important action, use secondary or tertiary buttons for all
  of them.**
- **Avoid multiple primary buttons on a screen.** They compete and cause confusion about
  what to do next. If everything is important, nothing is.

PUI's worked example: a "people to follow" list where every row has a primary Follow button.
Five primary buttons scream for attention and confuse the hierarchy. Switching them to
secondary (or even tertiary) fixes it.

## Use secondary buttons for equal-importance actions (PUI)

Secondary buttons are usually the alternative to the primary action, or the treatment for
several actions of equal importance.

**When actions are equally important, give them equal prominence.** Making one more
prominent creates bias. PUI's example: after deleting a suspicious email, "Report" and
"Don't report" are genuinely the user's call, so both are secondary.

## Use tertiary buttons for the least important actions (PUI)

Their low prominence makes them good for multiple actions on one screen, and for
**destructive actions you want to hold back**.

PUI's example: a share dialog where each row's "Remove" is a secondary button. Those pull
attention away from the primary "Send invite". Switching them to tertiary corrects the
hierarchy and, as a bonus, makes accidental removal less likely.

## Try to avoid disabled buttons (PUI)

A disabled button cannot be actioned, is usually very low contrast, and is used to stop
people taking unavailable actions.

Problems:

- **They strand people.** No feedback on why the button is not actionable
- **Low contrast** makes them hard to see for anyone with poor eyesight
- **They are not keyboard accessible**, which confuses keyboard users when focus skips them

**Alternatives, in order of preference:**

1. **Enable the button and validate on submit.** PUI's example: a payment form disables Pay
   until every field is filled. Someone who missed the first field is stuck wondering why
   the button does nothing. Enable it, and the moment they press it they learn exactly what
   they missed.
2. **Remove unavailable actions entirely and say why.** A profile with disabled Message and
   Call buttons until a follow request is accepted is confusing. Remove them and show
   "Private account. Request to follow this person to see their work and contact them",
   which also creates a clear focus on the one available action.
3. **Put a lock icon on regular buttons.** Keeps the actions discoverable and keeps contrast
   sufficient. Works especially well for premium features. Say why they are locked and how
   to unlock, either near the buttons or when they are pressed.

**If you must use a disabled button, make it more inclusive:**

- Put a message near it explaining why it is unavailable and what to do
- Add a tooltip saying the same
- **Keep it keyboard accessible**, so assistive-technology users can focus it and trigger the
  tooltip

**Note the conflict with CT**, which lists "disabled" as a normal button state alongside
default, focus, hover, active, and progress. Follow PUI.

## Button states (CT)

The full state set to design, when you do design states:

| State | When |
|---|---|
| **Default** | interactive and enabled, unchanged |
| **Focus** | highlighted via keyboard or another input method |
| **Hover** | cursor over the button |
| **Active / pressed** | clicked or tapped |
| **Progress** | the action is not immediate; communicates that it is in progress |
| **Disabled** | currently non-interactive, may be enabled later (see the section above) |

## Left-align buttons (PUI)

In most cases, order buttons **left to right, most important to least important**.

- English reads left to right in an F-shaped pattern, so the eye naturally goes to the left
  edge on the way down
- **Right-aligned buttons get missed** on large screens and by screen magnifier users
- The most important button is the one most people need, so putting it first lowers
  interaction cost for the majority

**On mobile: stack top to bottom, most important to least**, preserving the order. Make
buttons **full width** so both left- and right-handed people can reach them one-handed.

**On small dialog boxes.** Both conventions are defensible:

- Right-aligned indicates direction and momentum (primary takes you forward, secondary takes
  you back) and matches macOS
- Left-aligned matches Windows and many websites, and stays consistent with forms that have
  left-aligned buttons. Left in one place and right in another is confusing

PUI prefers **left, for consistency**, and notes that as long as the visual hierarchy is
right, the alignment does not significantly affect usability either way.

**CT disagrees**: forward on the right, back on the left, following the natural reading
direction. CT also notes that sites which do not want you to delete your account often swap
these deliberately, which is a dark pattern worth naming.

**On multi-step forms.** The common pattern (primary right, Back left) is problematic:

- The Back button sits in a prominent position and gets clicked by mistake, losing entered
  data
- The primary button ends up far from the form fields, raising interaction cost
- Right-aligned buttons get missed on large screens and by magnifier users

**Keep the primary button left-aligned, and put a tertiary "Back" at the top left**, because
that is where back lives on mobile, in browsers, and in breadcrumbs; because people may need
to go back mid-form without scrolling or tabbing to the bottom; and because it is much
harder to hit by accident after finishing the form.

**Exception:** for single fields like search and email subscription, putting the button on
the right of the field saves space, and connecting it to the field reinforces the
relationship and stops it being missed.

## Button text (PUI)

**A verb followed by a noun.** "Save post", "Discard message", "Edit article". Works in
almost every case.

Why it must be descriptive:

- Some people look at buttons **first**, because they are prominent. Descriptive text lets
  them act without reading the supporting text
- **Screen reader users jump straight to buttons and links**, so the text must make sense out
  of context

"Ok" and "Cancel" under "Save post for later?" become "Save post" and "Cancel".

## Target size (PUI, CT)

- **At least 48pt × 48pt.** This aligns with an 8pt grid and is slightly larger than WCAG's
  44pt recommendation
- Make **frequently used** buttons even larger
- **Separate buttons by at least 8pt** (PUI uses 16pt between buttons to be safe)
- For small interactive elements, **extend the target area beyond the visual bounds**, so a
  near-miss still triggers the action
- **But indicate the large target**, or people will not know it is there and will still aim
  precisely, spending the effort you were trying to save

CT's reference points: Material recommends 36 × 36px, Apple 40 × 40px. Use 48; it is safer
and lands on the grid.

**CT's sizing defaults**: web button horizontal padding 32px, vertical padding 18px, text
16pt. Full-screen width is acceptable on mobile. Do not go below 16pt text.

## Balance icon and text pairs (PUI, RUI)

When pairing icons with text, aim for **equal visual prominence**.

1. **Same weight.** Match the icon's stroke thickness to the text weight. This groups them
   by similarity and balances them visually.
2. **Similar size.** Match the icon size to the text size.
3. **Vary the contrast** when you cannot match weight and size. PUI's example: icons that are
   larger and thicker than their labels get the **medium** palette variation while the text
   keeps the **dark** variation, which pulls the icons back into balance.

This is RUI's "balance weight and contrast" applied to the most common case. Icons,
especially solid ones, cover a lot of surface area and feel emphasised; you cannot change
their weight, so lower their contrast.

## Add friction to destructive actions (PUI)

Friction means deliberately raising interaction cost so an action is harder to take by
accident. **Scale the friction to the severity of data loss.**

| Level | Treatment |
|---|---|
| **Initial friction** | Before the action exists on screen: make it **less prominent** (tertiary), move it **further away**, or **progressively disclose** it. **Do not colour it red**, which makes it more prominent |
| **Light friction** | Small data loss: a plain confirmation. "Delete message? Are you sure you want to delete this message? [Delete message] [Cancel]" |
| **Medium friction** | More: highlight the confirmation with a **red button and/or an icon**, warning that the action is destructive. Say the loss is unrecoverable |
| **Heavy friction** | A lot of data at risk: add a **checkbox that must be ticked** before the destructive action can run. "I confirm I want to delete my account" |

**Better than friction: allow undo.** Letting people recover removes the risk entirely.
"Message deleted / Your message was deleted successfully / [Restore message]".

This matches RUI's "semantics are secondary": destructive does not automatically mean big,
red, and bold. Hold the action back in the interface, then apply the red styling on the
confirmation step where destroying genuinely is the primary action.

## Button placement and scanning (CT)

Place buttons where the eye already looks. The two common scanning patterns are the
**F-pattern** and the **Z-pattern**. If a button sits outside the scan path, colour and size
will not rescue it.

Making primary and secondary actions visually different helps people think less.
