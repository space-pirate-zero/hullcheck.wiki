# Command line

```
hullcheck [flags] [path]
hullcheck [flags] diff [--base REF] [path]
```

`diff` is a subcommand, and the global flags compose with it from either side.
These are the same command:

```sh
hullcheck --no-banner diff --base main .
hullcheck diff --base main . --no-banner
```

A flag written after the path counts. `--` ends the flags for good, so a path
beginning with a dash can still be named. Two paths is an error, not a discarded
argument.

## Flags

### Output

| flag | |
|---|---|
| `--json` | emit the reading as JSON |
| `--markdown` | emit a PR-comment summary |
| `--badge` | write a self-contained SVG coverage badge to stdout |
| `--no-banner` | suppress the wordmark |
| `--version` | print version and exit |

The banner goes to **stderr** and only to a terminal, so `hullcheck --json | jq` is
byte-identical with and without a tty.

### Scoring

| flag | |
|---|---|
| `--print-manifest` | print a `.hullcheck.yml` derived from this reading, to stdout |
| `--verify` | prove each declared gate fails when its rule is broken |
| `--fail-under N` | exit 1 if gate coverage is below N percent |
| `--weighted` | judge `--fail-under` against severity-weighted coverage |

### Audits

| flag | |
|---|---|
| `--refusals` | prove your unattended tools stop when they claim to |
| `--provenance` | can your generated artifacts say where they came from |

### Insight

| flag | |
|---|---|
| `--since REF` | how coverage moved from REF to now |
| `--paths` | which top-level trees have gates, and which have none |
| `--clauses` | numbered clauses that were seen and **not** counted, and why |
| `--owners` | gates with one owner or none, from CODEOWNERS |

A **ref** given to `--since` or `diff --base` must not start with `-`: it is refused
rather than handed to `git archive`, where it would be read as an option.

`--clauses` is what makes the denominator auditable. "36 rules found in 4 policy
documents" reads like a measurement; this is how you check it.

### The scratch copy

`--verify` copies the repository once per rule, and `--refusals` twice per declared
refusal, so what that costs is worth controlling.

| flag | |
|---|---|
| `--scratch-plan` | measure what would be copied, and copy nothing |
| `--scratch-dir DIR` | create scratch copies here instead of `$TMPDIR` |
| `--max-copy SIZE` | refuse above this (default `2GiB`; `0` removes the limit) |
| `--max-files N` | refuse above this many files (default `200000`; `0` removes it) |

`SIZE` takes a unit: `512`, `100MB`, `2GiB`. See [[Verified mode]].

## Exit codes

The exit codes are the API.

| code | |
|---|---|
| `0` | a reading was produced |
| `1` | `--fail-under` was breached, or an audit found something |
| `2` | hullcheck refused — see the message |

Exit 2 is always a refusal with a reason: no policy documents, no manifest where one
is required, a manifest that will not parse, a tree too large to copy, a flag the
mode does not act on.

## Flags that do nothing are refused

`--json` means nothing to `diff`, and `--base` means nothing outside it. Both are
refused by name rather than accepted and ignored:

```
hullcheck: hullcheck diff does not act on --json.
  It reports the rules left unenforced since a baseline, and takes --base and --no-banner.
```
