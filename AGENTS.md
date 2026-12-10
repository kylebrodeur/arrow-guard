# AGENTS.md - arrow-guard

This repo is the Arrow.js (`@arrow-js/core` 1.0.6) guard: the scanner, its
runner, and the tests that prove what it catches.

## What belongs here

| Path | Rule |
|---|---|
| `guard/` | The scanner and its runner. It must stay free of any dependency beyond TypeScript, and it must resolve TypeScript from the repo being scanned. |
| `test/` | A case per guard rule, plus the runtime behaviour pins. A rule with no test is a rule that silently stopped working. |
| `scripts/build-guard.mjs` | The build. The guard ships as JavaScript. |
| `scripts/install.mjs` | The installer. |

## What does NOT belong here

- **The conventions.** The rulebook, the API reference, the field notes and
  the skills live in the skills repo. This repo enforces rules; it does not
  teach them.
- **The copy-ready pieces.** The component contract and the runtime helpers
  live in the components repo.
- **Product behaviour.** No host repo's components, no product's tokens.
- **A second copy of the guard.** If a repo already vendors the guard, that
  copy is a vendored copy and points back here.

## The rules for changing the guard

1. **A new rule needs a test.** The guard test file has one case per rule.
   A rule with no case is a rule that will be broken by the next refactor
   and nobody will notice.
2. **A rule change needs the behaviour suite re-run.** The behaviour suite
   pins what Arrow 1.0.6 actually does. If a rule change contradicts the
   behaviour, one of them is wrong.
3. **The guard scans itself.** `pnpm check` runs it over this repo's own
   source. A finding here is a finding in the guard.
4. **Do not widen the guard's scope.** It is a static SYNTAX scanner. It
   does not do type analysis, it does not know what is reactive, and it
   does not try.

## The rules for changing the installer

1. **It must not change the host repo's pipeline.** It adds a script and a
   directory. It does not edit `check`, does not touch CI, does not add a
   pre-commit hook. That is the host repo's decision.
2. **It must be reversible.** It writes to `tools/arrow-guard/` and
   `.omp/skills/`, and it records what it did in `UPSTREAM.md`.
3. **`--dry-run` must change nothing.** A dry run that writes is a bug.
4. **The skills are discovered, not listed.** They live in their own repo
   and that repo grows. A hardcoded list would silently install fewer
   skills than the family ships, with no error anywhere.

## The version pin

`@arrow-js/core` is pinned **1.0.6 exact** in the behaviour suite. That
suite pins what that version does. If the version moves, re-run the
behaviour suite and re-check the rules in the same change, or the guard
describes a version that is no longer installed anywhere.

## The checks

```sh
pnpm check
```

That is: the guard over this repo's source, the vitest suites, and the
Node test runner suite. All three must be green before a commit lands.

## The prose rules

No em dashes and no en dashes. No personal identifiers. No repo names from
other projects: a rule that mentions a particular codebase is a rule about
that codebase. No paths from a specific project.
