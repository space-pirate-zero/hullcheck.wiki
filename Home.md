# hullcheck

**Check the hull before you trust the air.**

hullcheck reads the rules your repository *states* — in `CONTRIBUTING.md`, `RULES.md`,
`SECURITY.md`, ADRs — finds the gates that actually *run*, and reports which rules are
held and which are only written down.

It imports nothing outside the standard library, makes no network calls of any kind,
and never writes to the repository it reads. Each of those is asserted by a gate in
this repository's own `Makefile`, not by a sentence in a README.

```sh
go install github.com/space-pirate-zero/hullcheck/cmd/hullcheck@latest   # Go 1.26+
hullcheck .
```

## The two claims it makes

A **reading** matches rules to gates by name and reference. It is a description, and
it says so.

A **score** is a reading whose links you have declared in `.hullcheck.yml` and whose
gates hullcheck has *proven* — by breaking each rule in a throwaway copy and watching
the gate fail. That is the difference between an experiment and a hopeful guess, and
it is what makes `FAKE` and `BROKEN` worth reading.

```sh
hullcheck --print-manifest . > .hullcheck.yml   # review it, add fixtures
hullcheck --verify .
```

## How the pieces fit

```mermaid
flowchart LR
    repo[("your repository")] --> docs["policy documents<br/>RULES.md, CONTRIBUTING.md, ADRs"]
    repo --> gsrc["gates<br/>Makefile, CI jobs, hooks, check scripts"]
    docs --> rules["rules<br/>numbered clauses, modal bullets"]
    gsrc --> gates["gates that run"]
    rules --> match{"matcher"}
    gates --> match
    match --> reading["READING<br/>HOLD / BREACH / UNLOGGED"]
    manifest[/".hullcheck.yml"/] -.->|"--verify"| proof["prove each gate<br/>in a scratch copy"]
    reading --> score["SCORE<br/>reading + proven links"]
    proof --> score
    manifest -.->|"--refusals"| ref["refusal audit"]
    manifest -.->|"--provenance"| prov["provenance audit"]
```

A reading needs nothing but the repository. Everything to the right of the dotted
lines needs a `.hullcheck.yml`, because only a declaration can be proven.

## Pages

| | |
|---|---|
| **[[Verdicts]]** | every word hullcheck reports in, and what earns it |
| **[[Command line]]** | flags, subcommands, exit codes |
| **[[Manifest format]]** | `.hullcheck.yml`, key by key, and the YAML subset |
| **[[How rules are found]]** | discovery, block scanning, auditing the denominator |
| **[[How rules are matched]]** | the three signals, and why a path is not one |
| **[[Verified mode]]** | control and treatment, the scratch copy, its limits |
| **[[Refusal audits]]** | proving your unattended tools stop when they claim to |
| **[[Provenance audits]]** | can a generated artifact say where it came from |
| **[[Continuous integration]]** | using it as a gate on its own |
| **[[Design notes]]** | the rules this tool holds itself to |

## The thing it is against

Silence. A rule nobody can test, a gate that passes when its rule is broken, a
refusal that was never actually tested, a coverage number with no denominator, a flag
accepted and ignored. Wherever hullcheck cannot earn a verdict it says so and stops —
`UNKNOWN`, `UNPROVABLE`, `REFUSED` — rather than reporting a number it did not
measure.
