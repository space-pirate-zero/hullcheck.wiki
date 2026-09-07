# Design notes

The rules this tool holds itself to. It has to survive its own tool: `make dogfood`
scores this repository against `CONTRIBUTING.md`, and a rule added there without a
gate fails CI.

## A verdict it cannot earn is not emitted

Wherever hullcheck cannot demonstrate something, it says so and stops rather than
reporting a number it did not measure.

- No policy documents → `UNKNOWN`, exit 2. A reading with no denominator is a lie.
- No declared refusal → `UNKNOWN`, exit 2. *Which is not the same as passing.*
- No declared provenance scheme → `UNKNOWN`, exit 2.
- A condition it could not build → `UNPROVABLE`, never `PROCEEDS` or `BROKEN`.
- A tree too large to copy → `REFUSED`, with the measurement, and nothing copied.
- A declaration that matched nothing → named on stderr, never silently dropped.
- A flag the mode does not act on → refused by name, never accepted and ignored.

## A false link is worse than a missing one

> A missed link is an understatement a user can correct; a false link is a lie they
> will act on.

Which is why the matcher drops directory names, requires two words agreeing for a
filename, discounts words common across the repository's gates, and reports `BREACH`
when in doubt. See [[How rules are matched]].

## An experiment, not a description

Every proof runs a **control** first. Without one, a gate that cannot run at all
exits non-zero and reads as a gate that works. The control is the difference between
an experiment and a hopeful guess, and it is what makes `FAKE` and `BROKEN` worth
reading.

The same shape applies to refusals: run it normally, then run it under the condition.

## It never writes to your repository

Asserted by `make readonly`, which runs the binary and fails on any working-tree
change. Verified mode applies every fixture inside a throwaway copy, and a `.git`
carried into that copy is never rewritten to point back at the original — that would
let a command under test write into the repository hullcheck is reading.

## Zero third-party dependencies

Asserted two ways by `make deps`: `go.mod` declares nothing, and nothing outside the
standard library appears in the resolved dependency graph. A supply-chain-adjacent
tool that carries a supply chain is a joke.

This is why the manifest parser is hand-written. See [[Manifest format]].

## No network calls

Asserted by `make network` as a property of the artifact — no network package in the
core's dependency graph — not as a promise in a README. The optional assist layer is
a separate binary; the core cannot reach a network even if it wanted to.

## A gate that cannot fail is worse than no gate

From this repository's own `Makefile`, about `make secrets`:

> Uses grep, not `git grep`. hullcheck `--verify` caught the git version as `FAKE`:
> `git grep` only searches tracked files, and where there is no git repository it
> errors, which the shell reads as "no match" — so the gate passed no matter what.

That is the tool finding a real fault in itself, and it is the argument for fixtures
in one paragraph.

## What it deliberately does not do

- Guess which of two rules an ambiguous declaration meant.
- Count every numbered clause as a rule by default — table-of-contents lines and
  section summaries would enter the denominator, which is the same error in the other
  direction. `--clauses` shows exactly what that choice excludes.
- Reuse one scratch copy across rules. Faster, and one rule's fixture would leak into
  the next rule's control.
- Flag an unattended gate that declares no refusal. Assertion gates whose whole job is
  to fail loudly would be flagged, and a confident-looking false finding is the one
  thing this tool must never produce.
