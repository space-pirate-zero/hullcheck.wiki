# Manifest format

`.hullcheck.yml` is where a reading becomes a score. Nothing writes it for you:
`--print-manifest` prints a draft to stdout, and adopting verified mode stays your
deliberate act.

```sh
hullcheck --print-manifest . > .hullcheck.yml
```

## The YAML subset

The parser is hand-written and covers a subset. That is a deliberate trade: a real
YAML library would be one dependency, and *zero third-party dependencies* is a claim
a supply-chain-adjacent tool should be able to make. Unknown keys are an error, not a
silently-ignored typo.

| | |
|---|---|
| scalars | plain or double-quoted, on one line |
| block scalars | `\|`, `\|-`, `>`, `>-` (and `\|+`, `>+`) |
| lists | inline `[a, b]`, or `- item` on their own lines |
| mappings | inline `{ k: v }`, or indented `k: v` lines |
| escapes | `\n`, `\t`, `\"`, `\\` inside double quotes |
| indentation | spaces, never tabs |

A line that does not fit says what does:

```
hullcheck: .hullcheck.yml: line 30: expected "key: value", got "Every render and every"
  this file is read by a small YAML subset parser: plain or double-quoted
  single-line values, block scalars (|, |-, >, >-), lists inline as [a, b] or as
  "- item" lines, and mappings inline as { k: v } or as indented "k: v" lines;
  indentation must be spaces
```

`--print-manifest` writes the same sentence as a header comment, since that file is
where people start editing.

## Rules

```yaml
version: 1
rules:
  - id: CONTRIBUTING-1.3
    source: CONTRIBUTING.md
    statement: "Every source file must be gofmt-clean before it is committed."
    severity: high
    gate:
      kind: makefile
      run: "make fmt"
      proves: "exits non-zero when any file is not gofmt-clean"
      fixture_path: internal/model/zz_fixture.go
      fixture_body: "package model\n\nfunc   Ugly( )   {}\n"
```

| key | |
|---|---|
| `id` | the rule id, as discovery produced it |
| `source` | **the policy document it came from** — see below |
| `statement` | the rule, in words |
| `severity` | `high`, `medium`, `low` |
| `gate.kind` | `command`, `ci-job`, `pre-commit`, `makefile`, `opa`, `test` |
| `gate.run` | the command |
| `gate.proves` | prose: what you claim the gate does. Documentation. |
| `gate.fixture_path` | a file whose presence violates the rule |
| `gate.fixture_body` | its content |
| `gate.needs_git` | copy `.git` into the scratch copy for this gate (a worktree's pointer is withheld; see [[Verified mode]]) |

Without a fixture, a gate is **declared but not proven**, and the report says so in
those words. A claim is not evidence.

### `source:` is half a rule's name

Rule ids are the clause number plus the document's basename, so a repository with
more than one `RULES.md` states two different rules called `RULES-5.3`. `source:` is
what tells them apart, and `--verify` addresses a rule by **document and id
together**.

A declaration that omits `source:` still works where the id is unique. Where it is
not, nothing is changed and hullcheck says so rather than picking one:

```
hullcheck: RULES-5.3: 2 rules in this repository carry that id and the declaration
names no source:, so none of them was changed and none was added
```

Two entries addressing the same rule are refused when the manifest loads.
`--print-manifest` marks any id it had to emit more than once.

A `source:` may carry a line number (`RULES.md:230`); it is ignored for matching,
because a line number moves on every edit and the document does not.

## Refusals

A refusal is a claim — *"this tool declines to proceed when X"* — written as an
experiment. See [[Refusal audits]].

```yaml
refusals:
  - tool: uploader
    when: "the credential is absent"
    run: "./upload.sh"
    unset_env: [GOOGLE_APPLICATION_CREDENTIALS]
    expect_exit: 2
    expect_output: "refusing to start"
```

| key | |
|---|---|
| `tool` | what is being audited |
| `when` | the condition, in words |
| `run` | the command, run twice: once normally, once with the condition |
| `fixture_path` / `fixture_body` | create the condition by writing a file |
| `remove` | create it by deleting a path |
| `empty_dir` | run against an empty directory instead of a copy |
| `env` | replace or add environment variables for the run that should refuse |
| `unset_env` | remove them |
| `needs_git` | copy `.git`, for a condition that is a git fact; run from a standalone clone |
| `expect_exit` | the exit code it claims to use when refusing |
| `expect_output` | a string it must print, so a crash is not read as a refusal |

`env: { TOKEN: "" }` means present-but-empty, which is a different condition from
absent; `unset_env:` says absent. A variable in both is a contradiction and is
refused. So is a name no shell could read back.

## Provenance

See [[Provenance audits]].

```yaml
provenance:
  - artifacts: "art/**/*.png"
    record: "{artifact}.meta.json"
    require: [source, model, license]
    ignore:
      - "art/**/thumbs/**"
```

| key | |
|---|---|
| `artifacts` | a glob, `**` supported |
| `record` | where the record lives; `{artifact}` and `{base}` expand |
| `require` | field names that must be present and non-empty |
| `ignore` | globs excluded from the artifact set |

A `record:` with neither placeholder is a single shared record, such as an SBOM
covering a whole tree. A record path that leads outside the repository, by `..` or a
symlink, reads `MISSING`.
