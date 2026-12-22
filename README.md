# AI Adoption Framework

A framework for assessing AI adoption in social impact organizations
(nonprofits, social enterprises, and impact ventures) as an operating-model
transition. It places an organization on one of five stages, from Resisting
to Enabling, and separately assesses its deployment scope (where AI acts and
who is exposed to it) and its risk exposure (the consequences if it goes
wrong). Organizations build capacity through a seven-step Adoption Loop, and
the framework tracks readiness across seven capacity domains, from
leadership and ownership to resources and sustainability.

## Current release

**9.4.0**, released 2026-12-03.

- [`v9.md`](v9.md): the framework text.
- [`v9.json`](v9.json): its 91 identifiers, each with where it sits in the
  text and its role (what places an organization at Resisting, a condition
  on the stage line, a deciding condition, a readiness condition, or a
  typical trait), and, where the role takes them, its capacity domain and
  Adoption Loop step. It also holds the crosswalk from every v8
  identifier.

Earlier major releases stay published: v8 (8.0.0), [`v8.md`](v8.md) and
[`v8.json`](v8.json); v7 (7.0.0), [`v7.md`](v7.md) and
[`v7.json`](v7.json); v6 (6.0.1), [`v6.md`](v6.md) and
[`v6.json`](v6.json).

See [CHANGELOG.md](CHANGELOG.md) for the release history.

## Next release (proposed)

**10.1.0**, proposed, not yet approved. [`v10.md`](v10.md) is the framework
text, written for the people who run and staff social impact organizations,
with three diagrams in [`images/`](images). From v10 the framework is the text
alone: there is no `v10.json`. The conditions, their identifiers and the
rules that turn answers into a result move to the AI Adoption Navigator's
assessment specification. Until 10.1.0 is released, 9.4.0 above is the
current release and the identifiers below apply to it.

## Citing a condition

Cite a condition by its identifier and version, for example `v9:S4.gate.7`.
An identifier is never reused: a retired identifier's crosswalk entry points
to whatever replaced it. A section that is not one of the enumerated lists is
cited by its heading instead.

| Family           | What it lists in v9                                              |
| ---------------- | ---------------------------------------------------------------- |
| `S<n>.def.k`     | The `n`th stage, from 1 (Resisting) to 5 (Enabling): reached when, requirements, traits |
| `S3.signal.k`    | Systematizing readiness checklist                                |
| `S4.gate.k`      | Innovating: two requirements and the readiness checklist         |
| `S4.exposure.k`  | Systematizing gates for the people the organization serves       |
| `S5.guardrail.k` | Enabling: reached when, requirements, and the readiness checklist |

v7 also had `flag.<domain>.k`, its fragility flags, and v6 had
`T12`/`T23`/`T34`/`T45`.k, its recommended stage transitions; both are
retired.

## Who changes it

The authors are Jacek Siadkowski and Radosław Taraszka, both of Tech To The
Rescue. A change starts as a proposal to them: open an issue.
[CONTRIBUTING.md](CONTRIBUTING.md) says what a proposal needs. Releases follow
[RELEASING.md](RELEASING.md).

## Licence

Code (`scripts/` and `.github/`) is licensed under [MIT](LICENSE-CODE).
Everything else, including the framework text and data, is licensed under
[CC BY 4.0](LICENSE). Copyright Tech To The Rescue.

Suggested attribution:

> AI Adoption Framework v9, by Jacek Siadkowski and Radosław Taraszka (Tech
> To The Rescue), CC BY 4.0.
