# arrow-guard

[![Check](https://github.com/kylebrodeur/arrow-guard/actions/workflows/check.yml/badge.svg)](https://github.com/kylebrodeur/arrow-guard/actions/workflows/check.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

The Arrow.js (`@arrow-js/core` 1.0.6) guard: a static scanner for the
footguns that pass `tsc` and fail only when the component renders.

Arrow's footguns are hard runtime errors that a type checker cannot see.
That makes them exactly the kind of thing a convention cannot enforce by
itself, so this repo ships a scanner for the ones a scanner can see, and a
test suite that pins the real runtime behaviour the rules rest on.

## Quickstart

```sh
# Install it into a repo.
node scripts/install.mjs /path/to/repo

# Run it.
cd /path/to/repo && node tools/arrow-guard/cli.mjs src stories
```

## What is in it

| Path | What it is |
|---|---|
| `guard/arrow-guard.ts` | The static scanner. Nine rules for the Arrow 1.0.6 footguns. |
| `guard/cli.mjs` | The command-line runner. Exit code 1 when there is a finding, so it works as a gate. |
| `test/arrow-guard.test.ts` | A case per rule, so a change to the guard cannot silently stop catching something. |
| `test/arrow-behavior.test.ts` | A pin of the real Arrow 1.0.6 runtime semantics. |
| `test/template-footguns.test.mjs` | The template-scanning guards, on the plain Node test runner so a repo needs no framework to run them. |
| `scripts/build-guard.mjs` | The build. The guard ships as JavaScript. |
| `scripts/install.mjs` | The installer. |

## Installing it into a repo

```sh
node scripts/install.mjs /path/to/repo
```

That copies the guard into `tools/arrow-guard/`, adds a `check:arrow` script
to `package.json`, and writes `tools/arrow-guard/UPSTREAM.md` so the
vendored copy says where it came from and when.

**The installer does not change the repo's pipeline.** It adds a script and
a directory. Wiring `check:arrow` into the repo's `check` and its CI is a
decision about that repo, and the guard only fails when it is actually run.

## Running the guard

```sh
node guard/cli.mjs src stories
```

With no arguments it scans `src`.

## The rules

| Rule | What it catches |
|---|---|
| `partial-attribute` | An expression that is only part of an attribute value. |
| `html-comment` | A literal HTML comment inside a template. |
| `raw-html` | `innerHTML` or `outerHTML` with data that is not a literal. |
| `dom-in-reactive` | A DOM node or a class instance inside `reactive()`. |
| `nested-binding-in-list` | A binding inside a binding inside a list. |
| `unkeyed-stateful-row` | A stateful row in a list, keyed by nothing. |
| `mixed-slot-kind` | A slot that renders two different kinds. |
| `classlist-on-queried-node` | A `classList` write on a node that holds bindings. |
| `colon-binding` | A `:name` binding, which is not an Arrow binding. |

## Waiving a finding

Put `// arrow-ok: reason` on the flagged line or the line above it.

```ts
// arrow-ok: the value is already a complete class string.
const className = `tone-${tone}`;
```

## What the guard cannot see

It reads TypeScript SYNTAX only. It does not know types, so it cannot tell
a function reference from a value, or a reactive object from a plain one.
It is a floor, not a ceiling.

## Why the guard ships as JavaScript

Node refuses to strip types from a file under `node_modules`. A TypeScript
guard therefore works from a vendored checkout and fails from an installed
one, which is the opposite of what a published tool needs. The source is
TypeScript; the shipped artifact is JavaScript, built by
`scripts/build-guard.mjs`.

## Why TypeScript is resolved at runtime

The guard uses the REPO's own TypeScript, not its own, so that the parser
deciding what the source means is the same one the repo's build uses. The
lookup walks up from the file being scanned, which finds a hoisted monorepo
install at the workspace root and a single-package install in the package's
own `node_modules`.

## Developing the guard

```sh
pnpm check
```

That runs the guard against the guard's own source, the vitest suites, and
the Node test runner suite. The guard scanning itself is deliberate: the
code that ships the guard is known to be clean against it.

## The version pin

`@arrow-js/core` is pinned **1.0.6 exact** in the behaviour suite, which
pins what 1.0.6 does and what the rules rest on. If the version moves, the
behaviour suite has to be re-run and the rules re-checked in the same
change, or the guard describes a version that is no longer installed
anywhere.

## Licence

MIT.
