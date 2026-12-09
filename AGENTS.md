# Agent and contributor rules

Read `.claude/skills/vns-coding-and-release-rules/SKILL.md` before writing code, opening a pull request or releasing. It holds the company rules.
This project was written before them: new work follows them, and old code is not rewritten in passing.

## This project

- Tests: `npm ci`, then `npm test` (Jest).
- Node: the CI workflow still uses Node 16, which no longer gets security updates. `node-sass` (no longer maintained) holds it back and also holds `tar` on an old major version. Replacing `node-sass` with `sass` is the way out.
- Docs: run `npm run docs` on your branch and commit the result. The pipelines no longer commit for you.
