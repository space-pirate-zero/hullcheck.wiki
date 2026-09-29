# How rules are found

Discovery is **structural, never inferential**. A rule is recognised by its shape —
a numbered clause, a bullet or heading carrying an obligation modal — not by a
model's opinion of what the prose means. That is the whole reason the reading is
reproducible and can run with the network off.

```mermaid
flowchart TD
    tree[("repository tree")] --> pol{"a policy filename, or<br/>Markdown in adr/, rfc/, policy/…?"}
    pol -->|no| skip["not read"]
    pol -->|yes| doc["policy document"]
    doc --> fence{"inside a fenced<br/>code block?"}
    fence -->|yes| none["states nothing"]
    fence -->|no| kind{"line shape"}
    kind -->|"numbered clause"| block["judge the whole block<br/>clause line + everything under it"]
    kind -->|"bullet or heading"| modal{"obligation modal?"}
    block --> gl{"Gate: line, or a<br/>modal in the block?"}
    gl -->|yes| rule["RULE<br/>severity from the modal"]
    gl -->|no| declined["declined<br/>listed by --clauses"]
    modal -->|yes| rule
    modal -->|no| none
```

## Which documents count as policy

By filename, wherever they appear:

`RULES.md` · `CLAUDE.md` · `AGENTS.md` · `CONTRIBUTING.md` · `CONVENTIONS.md` ·
`STANDARDS.md` · `POLICY.md` · `ARCHITECTURE.md` · `ENGINEERING.md` ·
`STYLE-GUIDE.md` · `STYLEGUIDE.md` · `SECURITY.md`

And any Markdown directly inside `adr/`, `adrs/`, `decisions/`, `rfc/`, `rfcs/`,
`policy/`, `policies/`.

## What counts as a rule

**A numbered clause** — `7.8 Every asset must record its provenance.` — is the
strongest structural signal that a document is stating rules rather than describing
them.

A clause is judged by its **whole block**: the clause line and everything under it up
to the next clause or heading. A rule written as a declarative headline with the
obligation in the bullets beneath it is a common style, and judging the headline
alone dropped the clause *and its whole subsection*:

```markdown
8.8 **Skills are living operator docs — every render updates them.**

  - The owning skill must be updated in the same PR as the render.

*Gate: make check-skills*
```

An explicit `Gate:` line inside the block is **sufficient on its own**, and beats the
length guard. If the document names a gate for a clause, the document has already
said it is a rule — the repository's own word, not the scanner's inference. That gate
annotation binds to the clause that owns the block.

**A bullet or heading** counts when it carries an obligation modal.

**Fenced code blocks state nothing.** A sample showing what *not* to do is full of
modals, so fences never grant an obligation.

## Modals and severity

Strong (severity `high`): must, must not, must never, never, always, shall, shall
not, do not, don't, cannot, may not, is forbidden, is banned, is required, are
required, is prohibited, no exceptions.

Soft (severity `medium`): should, should not, prefer, avoid, recommended, ought to.

Words matching on boundaries only, so `must` does not fire on `mustard`. A clause
mentioning *critical*, *security*, *secret* or *no exceptions* is `high` regardless.
Severity falls back to the block when the headline carries no modal.

## Auditing the denominator

A denominator nobody can check is the same problem as a rule nobody can test.

```sh
hullcheck --clauses .
```

```
  15 numbered clause(s) counted across 2 policy documents
  1 numbered clause(s) seen and not counted
  15 rule(s) in the denominator, counting bullets and headings too

  RULES-8.7          RULES.md:20
    Overview of the section that follows.
    no obligation in the clause or in the text beneath it
```

Every clause the scanner declines is listed with the reason and the line. A clause
counted nowhere is a rule nobody is measuring — give it an obligation, or a `Gate:`
line, and it joins the denominator.

## How gates are found

Gates come from `Makefile` targets, GitHub Actions and GitLab CI jobs,
`.pre-commit-config.yaml` hooks, `.rego` policies, and check scripts.

A target or script counts as a gate when its name contains one of: *check, verify,
lint, test, audit, validate, preflight, guard, enforce, policy, scan, assert, conform,
gate*. A `deploy` target runs; it does not enforce.

Check scripts are `.sh`, `.py`, `.bash`, `.rb`, `.js`, `.ts` files whose stem starts
with, ends with, or is word-separated by one of those fragments.
