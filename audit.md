# Audit: reviewing an existing product

**Use this when a project already exists and the question is whether the UX, the UI, and the
hierarchy actually hold up.** Works on a codebase, a live URL, a Figma file, or a screenshot.

Source keys: **RUI** = Refactoring UI · **PUI** = Practical UI · **CT** = Creative Tim.

The point of an audit is **findings that can be acted on**, ranked by harm. Not a list of
opinions. Every finding needs: what is wrong, **which rule and source it breaks**, who it
hurts, and the concrete fix.

---

## Scope first

Decide before you start, and say it in the report:

- **Surface**: which screens, which flows, which breakpoints. An audit of "the app" that is
  really an audit of three screens must say so
- **Depth**: are you checking rendered output only, or also the tokens and component code?
- **Blockers**: things you cannot check (states you cannot reach, data you do not have) get
  listed, not silently skipped

## The four passes

Run in this order. Each pass is cheap and catches a different class of problem. Do not skip
ahead to pass 4 because the visual problems are the ones you can see.

---

### Pass 1: System integrity

**The question: is there a system at all, and does the product obey it?**

This is where the highest-leverage findings live, because a violated system causes every
downstream inconsistency.

```
[ ] Count distinct font sizes actually rendered. More than 6 to 8 means no type scale
[ ] Count distinct font weights. More than 2 (regular + bold) is a finding
[ ] Count distinct greys. Are they from a ramp, or ad hoc?
[ ] Count distinct spacing values. Do they land on the 8pt scale?
[ ] Count distinct border radii. More than 3 is a finding
[ ] Count distinct shadows. More than 3 to 5 is a finding
[ ] Are shades generated on the fly (lighten/darken) instead of predefined? (RUI)
[ ] Do design tokens exist in code, or are values hardcoded per component?
[ ] Do usage guidelines exist? A token set with no rules will not survive a team (PUI)
[ ] Do two components that do the same thing look different? Do two that look the same behave
    differently? (PUI, similarity)
```

**How to gather this fast on a codebase**: grep for hardcoded values. `font-size`, `padding`,
`margin`, `gap`, `border-radius`, `box-shadow`, and hex codes. A long tail of one-off values
is the finding.

**Report it as**: "N distinct font sizes in use across M components; the scale defines 6.
Collapse to the scale." That is actionable. "Typography is inconsistent" is not.

---

### Pass 2: Accessibility

**The question: who is locked out?**

These are the findings that carry legal and ethical weight, and they are objective, so nobody
argues with them.

```
[ ] Body text ≥4.5:1                                                  (PUI, RUI)
[ ] Large text (≥24px regular, ≥18px bold) ≥3:1                        (PUI, RUI)
[ ] FORM FIELD BORDERS ≥3:1  ← the most common failure in real products (PUI)
[ ] Checkbox, radio, toggle, stepper borders ≥3:1                      (PUI)
[ ] Button shape ≥3:1 against its background                           (PUI)
[ ] Button text ≥4.5:1 against the button fill                         (PUI)
[ ] Two buttons distinguished only by fill: ≥3:1 between them          (PUI)
[ ] Meaningful icons ≥3:1                                              (PUI)
[ ] Placeholder text, if used at all, ≥4.5:1                           (PUI)
[ ] Text over images: does it hold contrast across the WHOLE image?    (RUI, PUI)
[ ] Is colour ever the ONLY signal? Errors, states, links, chart series (RUI, PUI)
[ ] Are text links inside body copy underlined, not just coloured?     (PUI)
[ ] Body copy ≥18px, line-height ≥1.5, line length 45 to 75 chars      (PUI, RUI)
[ ] Any text below 400 weight?                                          (RUI, PUI)
[ ] Pure black on white, or pure white on pure black?                  (PUI, CT)
[ ] Targets ≥48×48pt, ≥8pt apart                                        (PUI)
[ ] Do headings make sense read out of context, in a list?             (PUI)
[ ] Do link texts make sense out of context? Any "learn more"/"click here"? (PUI)
[ ] Are required AND optional fields both marked?                      (PUI)
[ ] Are there disabled buttons with no explanation? Keyboard focusable? (PUI)
[ ] Right-aligned buttons that a screen magnifier user would miss?     (PUI)
[ ] Second form column that a screen magnifier user would miss?        (PUI)
```

**Check APCA too**, especially on dark UI, where WCAG 2 is known to pass text that is hard to
read. Report anything that passes WCAG 2 but fails APCA at 75 as a risk, not a violation.

---

### Pass 3: Hierarchy and layout

**The question: does the screen tell you what matters?**

```
[ ] SQUINT TEST on every key screen. Blur it. Can you still tell what matters,
    and what the screen is for?                                        (PUI)
[ ] AMBIGUOUS SPACING: is any gap inside a group ≥ the gap around it?  (RUI)
    Check: label to input vs. between form groups
           heading to its own body vs. between sections
           bullet spacing vs. bullet line-height
           horizontal component groups, not just vertical
[ ] More than one primary button on a screen?                          (PUI)
[ ] Non-interactive elements wearing the brand colour? Coloured headings
    that read as links? Badges that look like buttons?                 (PUI)
[ ] Interactive elements that do NOT look interactive?                 (PUI)
[ ] Is hierarchy carried by font size alone, instead of weight + colour? (RUI)
[ ] More than 2 to 3 text colours in use?                              (RUI)
[ ] Grey text sitting on a coloured background?                        (RUI)
[ ] Icons dominating the text they sit beside?                         (RUI, PUI)
[ ] label: value tables where hierarchy is impossible?                 (RUI)
[ ] Section titles sized as h1 just because they are h1?               (RUI)
[ ] Mixed sizes on one line, centred instead of baseline-aligned?      (RUI, PUI)
[ ] More than one text alignment inside a single component?            (PUI)
[ ] Numbers in tables left-aligned?                                    (RUI, PUI, CT)
[ ] Not enough white space? Squint: can you distinguish the groups?    (RUI, PUI)
[ ] Components on percentage widths that should be fixed or max-width? (RUI)
[ ] Components that get WIDER at a smaller breakpoint?                 (RUI)
[ ] Icons scaled up from 16 to 24px originals? Screenshots scaled down? (RUI)
[ ] User-uploaded images at intrinsic aspect ratio wrecking the layout? (RUI)
```

---

### Pass 4: Flow and interaction cost

**The question: is the work the product asks of people actually necessary?**

This is the UX pass, and it is the one most audits skip because it needs you to walk the
flows rather than look at screens.

For each key flow, **count**: clicks, scrolls, typed characters, screen transitions, and
decisions.

```
[ ] Are actions next to the things they act on?                        (PUI, Fitts)
[ ] Dropdowns with ≤10 options that should be radio buttons?           (PUI)
[ ] Long dropdowns that should be autocomplete, or split into two fields? (PUI)
[ ] Numeric dropdowns that should be steppers?                         (PUI)
[ ] Form fields that are not essential? Every field must earn its place (PUI)
[ ] Optional fields that should be opt-ins with progressive disclosure? (PUI)
[ ] Long forms that should be stepped? Ungrouped forms that need headings? (PUI)
[ ] Inline validation firing while people type?                        (PUI)
[ ] Error messages that blame, apologise, or fail to say how to fix it? (PUI, CT)
[ ] Errors shown BELOW fields, where keyboards and autofill cover them? (PUI)
[ ] Hints below fields instead of above?                               (PUI)
[ ] Placeholder used as a label?                                       (PUI)
[ ] Destructive actions with no friction, or friction disproportionate
    to the data at risk? Is undo available instead?                    (PUI)
[ ] Important content hidden behind menus with no discoverability cue?  (PUI)
[ ] Unconventional patterns where convention would do?                 (PUI, Jakob)
[ ] Modified controls that dropped their iconic elements (radio circle,
    checkbox tick)?                                                     (PUI)
[ ] Empty states: designed, or a blank screen?                         (RUI)
[ ] Long strings and edge cases: does the layout survive them?         (PUI)
[ ] Truncation at the end where mid-string truncation would preserve
    distinguishability?                                                 (PUI)
[ ] Copy: front-loaded? Concise? Sentence case? Plain language?
    Consistent vocabulary (cart vs. bag, sign up vs. register)?        (PUI)
```

---

## Severity ranking

Rank findings, do not list them flat. Suggested tiers:

| Tier | Definition | Examples |
|---|---|---|
| **P0 Blocking** | Locks people out, or causes data loss | Form borders under 3:1; colour as the only error signal; destructive action with no friction or undo; disabled button that strands people |
| **P1 High** | Real usability cost for many people | Body text under 4.5:1; multiple primary buttons; ambiguous spacing in forms; inline validation; placeholder as label; body copy under 18px |
| **P2 Medium** | System decay; costs the team, compounds over time | 14 font sizes where the scale defines 6; ad hoc greys; hardcoded spacing; hidden important content; generic link text |
| **P3 Low** | Polish and consistency | Baseline vs. centre alignment; letter-spacing on caps; unnecessary borders; icon/text weight balance |

**Do not report every P3 you find.** A 200-item audit does not get acted on. Report the P0
and P1 exhaustively, group the P2 by pattern, and sample the P3.

---

## Report shape

For each finding:

```
[P1] Secondary buttons read as disabled
Where:   Checkout, Settings, and the invite dialog
Rule:    Avoid light grey buttons; disabled buttons are commonly light grey,
         so a light grey secondary reads as unavailable (PUI, button mistake #2).
         Its fill also measures 1.9:1 against the background, below the 3:1
         required for a UI element.
Hurts:   Everyone reading it as unavailable; vision-impaired users who cannot
         see the button shape at all.
Fix:     Unfilled rectangle, border and text in the action colour, border ≥3:1.
Effort:  One component; ~30 changed usages.
```

**Close the report with the systemic finding**, not a list. If 40 individual problems all
trace back to "there is no spacing scale and no usage guidelines", **that is the finding**,
and the 40 are evidence. Point at `greenfield.md` for the fix.

---

## When to say the system needs rebuilding, not patching

Be honest about this rather than producing a long patch list. Signals:

- No design tokens; values hardcoded per component
- More than ~10 distinct font sizes or more than ~15 greys in actual use
- Two or more competing visual languages inside one product (typically the result of an
  unfinished redesign)
- Accessibility failures in the **base** components (button, input, link), not in individual
  usages, meaning every screen inherits them
- No usage guidelines, and more than one person shipping UI

If three or more hold, the recommendation is: **fix the P0 accessibility failures now as
patches, then rebuild the token layer and the base components** following `greenfield.md`,
rather than paying to correct every instance downstream.
