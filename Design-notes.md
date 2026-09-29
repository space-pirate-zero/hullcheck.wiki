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
change. Verified mode applies every fixture inside a throwaway copy, and the copy is
walled off from the original:

- a copied `.git` **file** (worktree, submodule) has its absolute pointer withheld;
- a copied `.git` **directory** loses `core.worktree`, an absolute path back to the
  real checkout;
- commands under test do not inherit `GIT_DIR`, `GIT_INDEX_FILE` or the other
  repository-locating variables, and git's upward search stops at the copy.

Each of those was a real route. Before hullcheck#20, a gate under test could commit
into the real repository from a worktree, and a `git rm` in the copy deleted a real
file.

**A ref is never an option.** `--since` and `diff --base` pass a ref to `git archive`.
A ref starting with `-` is refused, and the ref goes after `--end-of-options`. Before
hullcheck#19, `--since "--output=<path>"` could truncate any file the user could write,
and `--base "--remote=<url>"` made a network call.

## Zero third-party dependencies

Asserted two ways by `make deps`: `go.mod` declares nothing, and nothing outside the
standard library appears in the resolved dependency graph. A supply-chain-adjacent
tool that carries a supply chain is a joke.

This is why the manifest parser is hand-written. See [[Manifest format]].

## No network calls

Asserted by `make network` as a property of the artifact — no network package in the
core's dependency graph — not as a promise in a README. The optional assist layer is
a separate binary; the core cannot reach a network even if it wanted to.

The assist layer tells you when your code leaves the machine, so that word has to be
true. "Local" is decided by parsing the URL's host (`localhost` or a loopback IP), not
by searching the string: a substring test once called `http://localhost.evil.example`
local. It also refuses to send an API key over plain `http://` to anything that is
not loopback.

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
