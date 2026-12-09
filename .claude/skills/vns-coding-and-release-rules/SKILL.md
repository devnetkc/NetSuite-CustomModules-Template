---
name: vns-coding-and-release-rules
description: The coding and release rules every V-Network Solutions project follows. Read before writing or changing code, opening a pull request, or releasing, in any company repository, old ones included.
---

# Coding and release rules

These hold in every company project. A project's own rules may add to them but never weaken them. Where a project's
rule and one here meet, the project's rule wins only if it is stricter.

## Code

- **New code in a JavaScript project is TypeScript.** Node runs it directly and the compiler checks types on every
  change and every test run; a type error stops the change. Browser code is TypeScript too, compiled by the deploy's
  build. No compiled copy is committed. Old JavaScript is converted folder by folder, not in passing.
- Never use the `else` keyword.
- Short functions. Early returns, not nested conditionals. No braces on a one-line conditional.
- `const` by default; `let` only where the value changes. No `!` in a ternary's test, no `!!` for a null check.
- An object parameter instead of a long list of positional arguments.
- Variants are unions with a literal tag, checked exhaustively, and stored with the same tag.
- Short `async`/`await` chains, one change each; a small helper for repeated boilerplate.
- One owner per concept: reuse, extend or combine it. Never write a second copy.
- American English in every word a person reads. Do not rename identifiers or stored values for spelling.

## Debugging and changes

- Shrink the failing case first, then halve the search. For a regression, `git bisect`.
- Before deleting an odd delay, check or workaround, find why it is there (`git log -S`).
- Before changing untested code, pin what it does now with a test.
- When a change cascades, go back to green and land the lowest piece first.
- Parse input once, at the boundary, into a strict type. Measure before optimizing.

## Pages a person reads

- Never an accessibility overlay widget. Fix the source to WCAG 2.2 AA: landmarks and heading order, labels and names,
  keyboard use with a visible focus ring, contrast, and a stop control for anything that plays by itself.
- Plain, specific words and spacing that groups related ideas.

## Releases

- Work on a branch. Never commit to or merge into the default branch; the project's owner merges the pull request.
- Never force-push, and never rebase or amend what has been pushed.
- No workflow or script commits into a branch under review or into the default branch. It checks and reports.
- Tests pass before the pull request opens; the pull request says what was run and what was not.
- The version moves once per release, with a changelog or release-note entry.
- Build and test on a Node release that still gets security updates.

## Always

- No secret, `.env` value, e-mail address, phone number, server address or real person's data in git.
- Never change a `LICENSE` file. Ask before adding a copyleft dependency.
- Commit subjects start with an emoji for the kind of change (✨ feature, 🐛 fix, 💄 styling, ♻️ refactor, 📝 docs,
  ✅ tests), then plain words.
- Never kill processes by name or pattern; stop only what you started, by its process id.
