<h1 align="center">nimbuu-ui-ux</h1>

<p align="center">
  <strong>An agent skill that makes your coding agent design interfaces from a system of rules, not from taste.</strong>
</p>

<p align="center">
  Works in Claude Code, Codex, GitHub Copilot CLI, and Amp.
</p>

---

## The problem

Ask any coding agent for a UI and you get plausible-looking output built on guessed values.
Spacing that does not come from a scale. Six font sizes because six felt right. A grey picked
from nowhere. Form borders at 1.8:1 that a person with low vision cannot see at all.

The agent is not short on taste. It is short on **constraints and rationale**. It cannot tell
you why `16px` instead of `20px`, because there was never a reason.

## What this is

A distilled decision system for interface design: named rules, decision tables, thresholds,
and the reasoning behind each one, structured so an agent loads only the part it needs.

Every rule carries its source and its rationale. The output is not "this looks better", it is
**"16pt, because it groups the label with its input and the next group is 32pt away"**.

It is deliberately opinionated. Where the sources disagree, this skill says so out loud,
picks one, and explains why, instead of hiding the conflict.

## Scope: UI first, UX second

Be clear on what you are installing. This is a **user interface** skill with meaningful
overlap into UX. It is strong on:

visual hierarchy · spacing systems · colour construction and contrast · typography ·
depth and elevation · forms · buttons and actions · interface copy · component anatomy ·
accessibility (WCAG 2.1 AA and APCA)

It touches, but is not a substitute for, the wider UX discipline: user research, information
architecture, journey mapping, service design, usability testing methodology. It gives you
**interaction cost** and **cognitive load** as working lenses, and the named laws (Fitts,
Hick, Jakob, Serial Position, Goal-Gradient), which is where UI and UX meet in practice.

If you want a research and discovery skill, this is not it.

## Three ways it fires

**1. Greenfield.** A new project with no design system, no tokens, no brand kit.
Instead of guessing, the agent walks `greenfield.md`: lock the spacing scale, then the type
scale, design in grayscale at mobile width, build the palette, lock elevation and radius, set
the grid, build components smallest first, then write the usage guidelines. Ten steps, worked
numbers, in dependency order.

**2. Audit.** An existing product, and the question is whether the UI and the hierarchy
actually hold up. `audit.md` runs four passes in a fixed order (system integrity →
accessibility → hierarchy → flow and interaction cost), ranks findings P0 to P3 by harm, and
closes with the systemic finding rather than a flat list of complaints. It also tells you
when to stop patching and rebuild the token layer.

**3. Any UI question.** Answered with a rule and its rationale, not a preference.

## Install

**Any host, one command** (via the [`skills` CLI](https://skills.sh)):

```bash
npx skills add Haamiahphp/nimbuu-ui-ux
```

**Or clone manually:**

```bash
# Cross-agent path: Codex, Copilot CLI, and Amp all read this
git clone https://github.com/Haamiahphp/nimbuu-ui-ux.git ~/.agents/skills/nimbuu-ui-ux

# Claude Code
git clone https://github.com/Haamiahphp/nimbuu-ui-ux.git ~/.claude/skills/nimbuu-ui-ux
```

**Want one copy serving both?** Clone to `~/.agents/skills/` and symlink:

```bash
git clone https://github.com/Haamiahphp/nimbuu-ui-ux.git ~/.agents/skills/nimbuu-ui-ux
ln -s ~/.agents/skills/nimbuu-ui-ux ~/.claude/skills/nimbuu-ui-ux
```

Edit in one place, both hosts see it.

## Making it fire automatically

The `description` in the frontmatter is what lets an agent pick the skill up on its own, and
on its own that is probabilistic. To make greenfield work reliably load it, add an explicit
instruction to your agent config.

**Claude Code** (`CLAUDE.md` or a memory):

```markdown
Any interface work: load the `nimbuu-ui-ux` skill BEFORE writing UI, not after.
New project with no design system: follow its `greenfield.md`.
Auditing an existing product: follow its `audit.md`.
```

**Codex** (`~/.codex/AGENTS.md`): the same three lines.

## What is inside

| File | Purpose | Size |
|---|---|---|
| `SKILL.md` | Mental models, non-negotiables, the three triggers, the conflicts table, chapter index | ~4k tokens |
| `greenfield.md` | Build a design system from zero, ten steps, worked numbers | ~3.2k |
| `audit.md` | Review protocol for an existing product: four passes, severity ranking, report shape | ~2.9k |
| `cheatsheet.md` | Every threshold and scale in one place | ~3.1k |
| `chapters/ch01` … `ch13` | Loaded on demand, one topic each | ~36k total |
| `glossary.md` | Every named term and law, with its source | ~2.9k |

**Only `SKILL.md` costs you context by default.** Everything else loads when the topic
actually comes up. That is the whole point of the structure.

**The chapters:** foundations · design system · hierarchy · layout and spacing · colour ·
typography · depth · forms · buttons · copy · images and icons · components · finishing
touches.

## Sample of what it enforces

```
WCAG 2.1 AA is the floor, and form field borders are the most commonly
missed part of it (3:1, not "light grey looks nicer").

Never colour alone. Errors, links, states, chart series: always a second
signal.

Spacing inside a group is always smaller than spacing around it.
Ambiguous spacing is a bug, not a style.

Two font weights. Regular and bold. Nothing under 400 for UI text.

One primary button per screen. If everything is important, nothing is.

Labels above inputs. Never placeholder-as-label.

Body copy >=18px, line-height >=1.5, 45 to 75 characters per line.

Targets >=48x48pt, >=8pt apart.

The brand colour marks interactivity, and nothing else. A coloured
heading reads as a link.

Polish last. Applied to a broken hierarchy, it makes things worse.
```

## Where the sources disagree

Three books do not agree, and pretending they do produces confident bad advice. The skill
documents ten real conflicts with a verdict and a reason. A few:

| Topic | The conflict | Verdict |
|---|---|---|
| **Justified text** | Two sources allow it with hyphenation; one says never for long body text, because the word-spacing rivers hurt dyslexic and cognitively impaired readers | **Never**, outside a deliberately print-mimicking layout |
| **Grids** | "Grids are overrated, use fixed widths" vs. "align everything to 12 columns" | **Both.** 12 columns for the page layout, fixed or `max-width` for components with an optimal size. Never shrink a component until the viewport forces it |
| **Type scales** | Ratio-generated vs. hand-crafted (ratios give fractional pixels and too few sizes for UI) | **Generate with a ratio, round to whole px, then hand-tune** |
| **Trend styles** | One source promotes glassmorphism and neumorphism; another names both as styles where clear hierarchy and sufficient contrast are very hard to reach | **Skip them.** Trend lists age; contrast requirements do not |
| **Contrast standard** | WCAG 2 only, vs. WCAG 2 plus APCA, which fixes cases where WCAG 2 is measurably wrong on dark backgrounds | **WCAG 2.1 AA as the compliance floor, check APCA too**, and trust APCA on dark UI when they disagree |

Full table in `SKILL.md`.

## Sources and attribution

This skill is a **synthesis**, written from scratch: cross-referenced rules, reconciled
conflicts, decision procedures, and audit protocols. It is not an excerpt, a translation, or
a substitute for the source material. Every rule is tagged with where the idea came from.

The thinking behind it comes from three books, and their authors deserve your money if this
skill is useful to you:

- **[Refactoring UI](https://www.refactoringui.com/)** by Adam Wathan and Steve Schoger.
  The best book in existence on why an interface looks designed. Hierarchy, colour ramps,
  depth, and polish. Tagged `RUI`.
- **[Practical UI](https://www.practical-ui.com/)** by Adham Dannaway.
  The most rigorous of the three on usability and accessibility. Forms, buttons, contrast,
  and interface copy. Tagged `PUI`.
- **[Fundamentals of Creating a Great UI/UX](https://www.creative-tim.com/)** by Elisa
  Paduraru, Creative Tim. Component catalogue and page anatomy. Tagged `CT`. Its 2021 trend
  advice is dated and the skill says so.

**Buy the books.** A skill gives your agent working rules. The books give *you* the judgement
to know when to break them, and they are worth reading in full.

Structure inspired by [book-to-skill](https://github.com/virgiliojr94/book-to-skill).

## Contributing

Useful contributions, roughly in order of value:

- **A conflict I got wrong.** If the verdict in the conflicts table is defensible the other
  way, argue it with the reasoning, not the vibe
- **A rule that failed in production.** Real counterexamples are worth more than more rules
- **A missing chapter.** Motion and micro-interaction, data visualisation, and internationalisation
  are the obvious gaps
- **Host compatibility.** If it misbehaves in your agent, open an issue with the transcript

Keep the format: every rule carries a source tag and a rationale. A rule without a reason does
not go in.

## Licence

MIT. See [LICENSE](LICENSE).

The MIT licence covers this skill: the synthesis, the structure, the reconciliations, and the
protocols. It does not extend to the source books, which remain the property of their authors.
