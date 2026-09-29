# How rules are matched to gates

The matcher is deliberately conservative. The worst failure this tool can have is
crediting an unrelated gate against a rule, because that inflates coverage and
manufactures exactly the confidence the tool exists to puncture.

> A missed link is an understatement a user can correct; a false link is a lie they
> will act on.

When in doubt it reports `BREACH`.

## Three signals, in descending order of trust

```mermaid
flowchart TD
    r(["rule + candidate gate"]) --> a{"the rule names the gate<br/>(Gate: line)?"}
    a -->|yes| hold1["HOLD<br/>the repository's own word"]
    a -->|no| tok["tokens: ≥ 5 chars, not stopwords,<br/>not in > 25% of gates, directories dropped"]
    tok --> b{"one distinctive word shared with<br/>the gate's name or command?"}
    b -->|yes| hold2["HOLD"]
    b -->|no| c{"two distinct words shared<br/>with the gate's filename?"}
    c -->|yes| hold3["HOLD"]
    c -->|no| br["no link, and BREACH<br/>if no gate links at all"]
```

**1. The rule names its gate.** A `Gate: make preflight` annotation is the repository's
own word, and nothing beats it. A path written there is trusted, because writing it
there is a deliberate act.

**2. The gate's name or command.** Those are what a human chose to describe what the
gate does. One distinctive shared word is a link.

**3. The gate's filename.** Weak — it takes **two distinct words agreeing**.

## Directories are never evidence

In a flat repository a path adds a couple of words. In a monorepo the path *is* a
topic list: `books/meatware-nightly/check_brand.py` offers `books`, `meatware`,
`nightly` and `brand` to any rule that mentions any of them.

A path is treated as a path wherever it appears — in the gate's file **or inside its
command** — because a check script's command is its own path, and
`cd books/meatware-nightly && make check` ends in a directory name that describes
nothing.

## Words common to the repository are not evidence either

A word appearing in more than a **quarter of the repository's gates** carries no
match. `books` matching 43 of 206 gates is describing the repository, not the rule.
The share is only judged where there are at least eight gates; one in four of three
gates is noise.

## Stopwords and short words

A token must be at least five characters. Short words are almost never distinctive
(*data*, *code*, *file*), and matching on them is how a coverage number becomes
fiction.

Two kinds of stopword: grammatical filler, and *the vocabulary of gates themselves*.
Every checker mentions "check" and "test", so those words carry no information about
**which** rule a gate enforces.

Matching is on whole tokens, never substrings — substring matching turns `test` into
a hit on `latest`. A trailing plural `s` is stripped so `assets` and `asset` agree,
and no more: a real stemmer would create matches that cannot be explained to a user.

## Every match says where it came from

```
"provenance" appears in both the rule and the gate's name "check-provenance" (Makefile)
"sidecar" and "provenance" appear in both the rule and the filename provenance_sidecar.sh
the rule names its gate: "make deps"
```

So it can be argued with. If a match is wrong, declare the truth in
[[Manifest format|.hullcheck.yml]] — in verified mode the manifest is authoritative.
