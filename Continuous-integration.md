# Continuous integration

## As a GitHub Action

The repository is a composite action. It builds hullcheck with `setup-go` (Go 1.26)
on the runner, so there is nothing to publish and nothing to install.

```yaml
permissions:
  contents: read

jobs:
  hullcheck:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0          # diff-base and since need history
      - uses: space-pirate-zero/hullcheck@v1
        with:
          diff-base: ${{ github.event.pull_request.base.sha }}
```

**`v1` moves; a SHA does not.** `v1` is a moving major tag: it follows the newest v1
release, so fixes arrive without editing the workflow. To freeze instead (GitHub's
advice for any third-party action), pin the commit `v1` points at:

```sh
git ls-remote https://github.com/space-pirate-zero/hullcheck refs/tags/v1
```

`v1` was first cut on 2026-09-28. Before that the repository had no tags, and a
workflow using `@v1` died at `startup_failure` before a step ran.

| input | default | |
|---|---|---|
| `path` | `.` | directory to read |
| `fail-under` | *(empty)* | fail below this gate coverage %; empty reports without failing |
| `weighted` | `false` | judge `fail-under` against severity-weighted coverage |
| `verify` | `false` | prove each declared gate (runs the manifest's commands) |
| `since` | *(empty)* | report how coverage moved from this ref |
| `diff-base` | *(empty)* | fail on rules newly unenforced since this ref |
| `format` | `text` | `text`, `json` or `markdown` |
| `summary` | `true` | write the reading to the job summary |

Outputs: `coverage`, `weighted-coverage`, `breaches`. They are filled even when the
gating step fails the job.

```mermaid
flowchart LR
    s1["setup-go 1.26"] --> s2["build hullcheck<br/>from the action's source"]
    s2 --> s3["read<br/>--json, never fails"]
    s3 -->|"outputs"| out[/"coverage, weighted-coverage, breaches"/]
    s3 --> s4{"summary?"}
    s4 -->|true| s5["--markdown to<br/>the job summary"]
    s4 --> s6{"diff-base set?"}
    s5 --> s6
    s6 -->|yes| d["diff --base REF<br/>gate on new breaches"]
    s6 -->|no| r["reading with since, verify,<br/>weighted, fail-under"]
```

Inputs reach the action's shell only through environment variables, never pasted
into its script, so an input fed from something a contributor controls (a branch
name, a PR title) is data, not code. That was fixed in hullcheck#19; before it, an
input wired to `github.head_ref` ran as shell.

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

```mermaid
sequenceDiagram
    autonumber
    participant H as hullcheck diff
    participant G as git
    participant T as temp dir
    participant W as working tree
    H->>H: refuse a ref starting with "-"
    H->>G: git archive --end-of-options BASE
    G->>T: tar -x (60 s limit)
    H->>T: read the base
    H->>T: delete the temp dir
    Note right of H: no policy at base is fine:<br/>every breach then counts as new
    H->>W: read the working tree
    H->>H: new = breaches in W not in base,<br/>keyed by document + id
    alt none new
        H-->>H: exit 0
    else some new
        H-->>H: exit 1, list them
    end
```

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

`--verify` executes commands your manifest declares, **with the job's environment**.
Whoever can edit `.hullcheck.yml` can run code there. Run it on `pull_request`, where
a fork's run gets no secrets. **Never on `pull_request_target`**, or any trigger that
checks out untrusted code next to credentials. Keep the job's token read-only
(`permissions: contents: read`).

It also copies the repository once per rule. On a large repository, bound it:

```sh
hullcheck --no-banner --scratch-plan .            # what would this cost
hullcheck --no-banner --scratch-dir "$RUNNER_TEMP" --verify .
```

## Reading the exit codes

`0` a reading was produced · `1` `--fail-under` was breached, or an audit found
something · `2` hullcheck refused, and the message says why.

Exit 2 in CI is never a silent pass: no policy documents, no manifest, a manifest that
will not parse, a tree too large to copy, a flag the mode does not act on.
