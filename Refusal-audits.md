# Refusal audits

```sh
hullcheck --refusals .
```

The naive version of this audit greps scripts for `exit 1` and guesses. That produces
confident-looking nonsense, which is worse than saying nothing.

This is not that. A refusal is a claim — *"this tool declines to proceed when X"* —
and a claim is testable. The audit runs each tool **twice**: once normally, and once
with the condition present. Only a tool that works in the first case and stops, in
the declared way, in the second has proven anything.

The verdict that matters is `PROCEEDS`: a tool that claims to stop and does not. That
is a silent downgrade, and it is the failure the whole project is about.

## Two runs, two copies

```mermaid
sequenceDiagram
    autonumber
    participant H as hullcheck
    participant A as copy A (control)
    participant B as copy B or empty dir (treatment)
    participant T as tool
    H->>A: fresh copy
    H->>T: run in A, ambient environment
    T-->>H: exit code
    alt control failed or hung
        H-->>H: BROKEN (or UNPROVABLE for a git fact with no repository)
    else control succeeded
        H->>B: fresh copy, or an empty directory (empty_dir)
        H->>B: remove / write fixture_path
        H->>T: run in B with env / unset_env applied
        T-->>H: exit code + output
        H-->>H: judge (below)
    end
```

A second copy, not the first one reused: whatever the control run wrote must not
leak into the treatment.

```mermaid
flowchart TD
    t(["treatment result"]) --> hung{"hung?"}
    hung -->|yes| b1["BROKEN<br/>hung instead of refusing"]
    hung -->|no| z{"exit 0?"}
    z -->|"yes, and the condition is a git fact<br/>with no repository in the copy"| u["UNPROVABLE"]
    z -->|yes| p["PROCEEDS<br/>a silent downgrade"]
    z -->|no| e{"exit = expect_exit?"}
    e -->|no| b2["BROKEN<br/>a crash is not a refusal"]
    e -->|yes| o{"output contains<br/>expect_output?"}
    o -->|no| b3["BROKEN<br/>may have failed for another reason"]
    o -->|yes| ok["REFUSES, proven"]
```

## Creating the condition

| how | key |
|---|---|
| a file appears | `fixture_path` + `fixture_body` |
| a path is gone | `remove` |
| there is nothing to work with | `empty_dir: true` |
| a variable is different | `env: { … }` |
| a variable is gone | `unset_env: [ … ]` |
| the checkout is a git worktree, or is not a repository | `needs_git: true` (+ `remove`/`fixture_path`) |

## Environmental conditions

Writing and deleting files covers *"the input is absent"* well. It does not cover
what unattended tools actually refuse on.

```yaml
refusals:
  - tool: merch-cost
    when: "node is not on PATH"
    run: "python3 publishing/merch_cost.py --check"
    env: { PATH: "/usr/bin:/bin" }
    expect_exit: 1
    expect_output: "needs `node`"

  - tool: uploader
    when: "the credential is absent"
    run: "./upload.sh"
    unset_env: [GOOGLE_APPLICATION_CREDENTIALS]
    expect_exit: 2
```

The **control still runs in the unmodified environment**, which is what keeps the
standard "it worked normally, then stopped in the declared way" and stops a broken
tool passing as one that refuses. The verdict names the change that proved it:

```
REFUSES  uploader  proven: worked normally, then stopped with exit 2 and said so
                   (with GOOGLE_APPLICATION_CREDENTIALS unset)
```

`env: { TOKEN: "" }` is present-but-empty, a different condition from absent.
A variable in both `env:` and `unset_env:` is a contradiction and is refused, as is a
name no shell could read back — a declaration that cannot mean anything must not be
audited as though it did.

**On a replaced `PATH`:** the shell hullcheck starts is found on the ambient `PATH`,
so the command always runs, but anything the command itself looks up is subject to
the new `PATH`. Prefer `./tool.sh` over `sh tool.sh`, or exit 127 will be reported as
a crash — which is what it is.

**Check that the replaced `PATH` actually creates the condition where you run it.**
`PATH=/usr/bin:/bin` hides `node` on macOS, but on a Linux box where `node` comes from
the distribution's package it *lives* in `/usr/bin`. There the condition is never
created, the tool runs normally, and the verdict is a false `PROCEEDS`. The same
`PATH` may also select a different interpreter than the control used (macOS's system
`python3`, say); pin `expect_output` so a version error cannot pass as a refusal.

**Prove the entry can fail before you trust it.** Break the refusal on purpose (make
the tool carry on without the thing it needs), run `--refusals`, and expect
`PROCEEDS`. A `REFUSES` that could never have been anything else proves nothing.

## Git conditions

A tool that refuses to run inside a linked worktree checks whether `.git` is a file.
In a copy with no `.git` at all that is false, so the refusal cannot fire and the tool
runs happily. Calling that `PROCEEDS` would send someone to break a working check.

```yaml
  - tool: asset-indexer
    when: "the checkout is a git worktree"
    run: "./index.py"
    needs_git: true
    remove: ".git"
    fixture_path: ".git"
    fixture_body: "gitdir: /elsewhere/.git/worktrees/w\n"
    expect_exit: 1
    expect_output: "refusing to index"
```

Without `needs_git`, a git-shaped condition is reported `UNPROVABLE` and named:

```
UNPROVABLE asset-indexer   the tool ran to success, but the condition is a git fact
                           and the scratch copy has no .git, so it was never put in
                           the situation it claims to refuse - add needs_git: true
```

Whether the condition could exist is read off the copy, not off the flag: a directory
that is not a git work tree has no `.git` to carry, and the message says so instead of
recommending a flag that would change nothing.

**Run git-condition refusals from a standalone clone.** From a linked worktree the copy
is *already* a worktree: its `.git` is a file, with the real pointer withheld (see
[[Verified mode]]). A worktree refusal therefore fires in the control run too, and the
verdict is `UNPROVABLE`, naming the linked worktree as the reason.

## Exit codes

`0` all proven · `1` a `PROCEEDS`, or an `UNPROVABLE` · `2` no refusal is declared.

`UNPROVABLE` is not a pass. A green build on a claim nothing tested is the silent
downgrade this audit is for.

No refusal declared is `UNKNOWN`, not a pass either — *which is not the same as
passing*.

## What this audit deliberately does not report

An earlier version also flagged every unattended gate that declared no refusal. Run
against this repository it flagged `fmt`, `deps` and `network` — assertion gates whose
entire job is to fail loudly. Telling their author to "declare a refusal" is a
confident-looking false finding, which is the one thing this tool must never produce.
If it cannot be proven, it is not reported.
