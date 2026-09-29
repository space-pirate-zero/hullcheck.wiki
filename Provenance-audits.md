# Provenance audits

```sh
hullcheck --provenance .
```

Three questions somebody will eventually ask about a generated artifact: where did it
come from, may we ship it, can we reproduce it. Provenance is the only one of those
you can never recover later.

Declaring the scheme is what makes the audit arithmetic instead of guesswork.
hullcheck does not need to know whether you use sidecars, SPDX, CycloneDX, in-toto or
C2PA — only where the artifacts are, where the record lives, and which fields must be
filled.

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
| `artifacts` | a glob over the tree; `**` matches any depth |
| `record` | where the record lives. `{artifact}` expands to the artifact path, `{base}` to it without its extension. A path with neither is a single shared record, such as an SBOM covering a whole tree. |
| `require` | field names that must be present **and non-empty** |
| `ignore` | globs excluded from the artifact set |

## Verdicts

```mermaid
flowchart TD
    a(["artifact matching artifacts:<br/>and not ignore:"]) --> x["expand record:<br/>{artifact}, {base}"]
    x --> in{"record inside the repository<br/>and readable?"}
    in -->|no| miss["MISSING"]
    in -->|yes| req{"require: declared?"}
    req -->|no| rec1["RECORDED"]
    req -->|yes| js{"parses as JSON?"}
    js -->|no| inc1["INCOMPLETE"]
    js -->|yes| fl{"every required field<br/>present and non-empty?"}
    fl -->|no| inc2["INCOMPLETE<br/>names the absent fields"]
    fl -->|yes| rec2["RECORDED"]
```

| | |
|---|---|
| `RECORDED` | a record exists and every required field is filled |
| `INCOMPLETE` | a record exists but does not answer |
| `MISSING` | no record at all |

`INCOMPLETE` is the interesting one: a record that exists and does not answer is the
shape most provenance drift takes.

**A record is read from inside the repository and nowhere else.** The `record:`
template is manifest text that a pull request can change. A template that climbs out
with `..`, or a record that is a symlink out of the tree, reads `MISSING`: a record
outside the repository is not provenance for it, and reading it would turn the verdict
into an oracle for files elsewhere on the machine.

## Exit codes

`0` everything recorded · `1` anything missing or incomplete · `2` no scheme
declared.

Undeclared is `UNKNOWN`, not zero percent and not a hundred. Without a scheme there
is nothing to be a share *of*.
