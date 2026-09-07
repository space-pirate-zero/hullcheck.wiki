# Continuous integration

## As a ratchet

Fail the build below a threshold. Weighted coverage weights each rule by declared
severity, so gating three trivial rules cannot outscore gating one expensive one.

```sh
hullcheck --no-banner --fail-under 80 --weighted .
```

## As a pull-request gate

Adding a rule without adding its gate is the one change a living codebase cannot
accept. Pre-existing gaps are not the PR's fault and do not fail it.

```sh
hullcheck --no-banner diff --base origin/main .
```

Exit 1 lists the rules the branch added without gates, with their source lines.

## From a Go test suite

Adding hullcheck to a Go project should cost one test function.

```go
func TestGateCoverage(t *testing.T) {
    hullcheck.AssertCoverage(t, ".", 80)
}
```

Or ratchet instead of threshold — a repository can carry known gaps without letting
new ones in:

```go
func TestNoNewBreaches(t *testing.T) {
    hullcheck.AssertNoNewBreaches(t, ".", "RULES-4.2", "RULES.md#RULES-5.3")
}
```

A waiver may be a bare rule id, or a `Finding.Key` (`document#id`) where two policy
documents share a basename and a bare id would waive both.

## As a PR comment

```sh
hullcheck --no-banner --markdown . >> "$GITHUB_STEP_SUMMARY"
```

## As a badge

```sh
hullcheck --no-banner --badge . > coverage.svg
```

Self-contained SVG on stdout, no network call, nothing fetched at render time.

## Verified mode in CI

`--verify` executes commands your manifest declares, and copies the repository once
per rule. On a large repository, bound it:

```sh
hullcheck --no-banner --scratch-plan .            # what would this cost
hullcheck --no-banner --scratch-dir "$RUNNER_TEMP" --verify .
```

## Reading the exit codes

`0` a reading was produced · `1` `--fail-under` was breached, or an audit found
something · `2` hullcheck refused, and the message says why.

Exit 2 in CI is never a silent pass: no policy documents, no manifest, a manifest that
will not parse, a tree too large to copy, a flag the mode does not act on.
