# Releasing the framework

The framework is the method: its authors, Jacek Siadkowski and Radosław
Taraszka (Tech To The Rescue), write it. This is how a release is made.

## Steps

1. **Proposal.** A change starts as a proposal to the authors. Open an issue
   describing it.
2. **Draft and review.** The text is drafted and read before anyone approves
   it. See [Writing and checking the text](#writing-and-checking-the-text).
3. **Approval.** The authors approve it: one author's approval for a patch or
   minor release, both authors' approval for a major release. Each approval says
   where it was given, for example a PR comment, an email, or a Slack link.
   Only an author writes an `Approved:` line. The first release, 6.0.0,
   recorded v6 as its authors had already released it, so one approval
   sufficed.
4. **Number and changelog.** The release gets its number (major, minor, or
   patch) and a CHANGELOG.md entry. Up to v9, a major release also gets a
   crosswalk from the previous identifiers, in `v<N>.json` under
   `crosswalk`. From v10 the framework is the text alone, `v<N>.md`; its
   conditions and their identifiers are in the AI Adoption Navigator's
   assessment specification.
5. **Publish.** The release is published. The same text goes to this
   repository, the review copy in Google Docs, and the Navigator's framework
   pages. Each tool that reads the framework reviews it on its own side.

## Writing and checking the text

Every change to the text goes through steps 1 to 3. A new or rewritten
section also goes through steps 4 and 5.

1. **Draft from what we know.** A change can come from reviewers' comments,
   research, work with organizations in TTTR's programs, use of the
   Navigator, or the way the authors explain the framework in conversation.
   The proposal says where it comes from. Conversations help most with
   wording: how an author explains an idea out loud is usually clearer than
   how a rule states it. The text does not quote private conversations or
   point to the people in them, and an author confirms any fact that comes
   from one.
2. **Compare it with the rules.** The text must not ask for more or less than
   the conditions in the Navigator's assessment specification. If a rule has
   to change, that is a separate decision for the authors.
3. **Have someone else read it.** Someone who did not write the draft reads it
   and marks what they do not understand.
4. **Read it aloud.** One author reads the section aloud and changes what they
   would not say to a nonprofit director.
5. **Ask people from nonprofits.** Two or three people who do not know the
   framework read the section and say in their own words what it means for
   their organization. Where they get it wrong, the text changes.

## Release types

- **Major.** Stages, domains, or identifiers change, or a rule changes so
  that an organization's placement can change. A major release comes with a
  crosswalk from the previous identifiers.
- **Minor.** A condition is clarified or added, and the same answers still
  give the same result.
- **Patch.** Wording, errata, or new identifiers for existing text.

## Mechanics

Run:

```
node scripts/release.mjs <version>
```

This writes the CHANGELOG.md entry skeleton with the SHA-256 hash and
`Approved: TODO`. An author replaces the TODO with the approval line.

Run:

```
node scripts/check.mjs
```

This must pass. CI runs it on every pull request.

After the pull request merges, an author tags `v<version>` and creates a
GitHub release.

## The hash

The release hash covers the text and the identifiers together:

```
cat v6.md v6.json | shasum -a 256
```

From v10, a release has no JSON file and the hash covers the text alone:

```
shasum -a 256 v10.md
```

The CHANGELOG.md entry for each release records this hash.
