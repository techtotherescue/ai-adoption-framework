# Proposing a change to the framework

The framework's authors decide every change ([README](README.md), Who changes
it). This file says what a proposal needs, so the authors can judge it and the
tools that read the framework can follow it.

## Before proposing a rule change

Do not change a stage rule just because a factor appears often in the
research. First test whether the change helps teams identify a real gap or
choose a better next step. Keep safeguards that address harm even when
adoption studies rarely measure them.

A change that makes a condition harder to meet moves organizations to a lower
stage. Say which organizations it would move, and why their new placement is
more accurate.

## What to put in the issue

- What changes: the current text and the proposed text.
- Where it comes from: a reviewer's comment, research, work with
  organizations, use of the Navigator, or a conversation. Link the source if
  it is public.
- Which conditions and sections it touches, by identifier ([README](README.md),
  Citing a condition).
- Whether the same answers could give a different result. If they could, the
  release is major ([RELEASING.md](RELEASING.md), Release types).
- An organization whose result the change affects, or why none is affected.

## What a change touches

From v10 the framework is the text alone, `v<N>.md`. The conditions, their
identifiers and the rules that turn answers into a result are in the AI
Adoption Navigator's [assessment specification](https://navigator.techtotherescue.org/methodology/rules).

- **A change to the text** touches `v<N>.md`, and any other place in the text
  that says the same thing. It goes through the checks in
  [RELEASING.md](RELEASING.md), Writing and checking the text.
- **A change to a condition or a rule** is made in the Navigator's
  specification. The authors still approve it. Check whether the text has to
  change with it.

### Up to v9

In v9 and earlier, the conditions are part of the framework, in the text and
in `v<N>.json`.

A new or changed condition:

- its row in the stage's table in §5, with a How to check question that asks
  one thing;
- its entry in `v<N>.json` under `conditions` (identifier, list, text, where,
  role, domain, Adoption Loop step) and its list's count under `lists`;
- a new identifier in its family; a retired identifier is never reused;
- the counts in §5's opening table and in the §6 domain table, when a
  condition is added, removed or moved;
- in a major release, a crosswalk entry when its text changes.

A new capacity domain:

- a row in the §6 table, with its diagnostic question and typical support
  pathways;
- its observable indicators in §6;
- its conditions in the lists of Systematizing, Innovating and Enabling;
- a check that the order of recommendations in §7 still holds.

For v9 and earlier, `node scripts/check.mjs` checks that the text and
`v<N>.json` agree. Run it for every change: it also checks the changelog.

## What it means for tools that read the framework

Each tool reviews a release on its own side ([RELEASING.md](RELEASING.md)). A
new or changed condition that counts toward a stage, and any new domain, needs
work in each tool before the tool can use the release. The Navigator, for
example, has to read each such condition from its answers.
