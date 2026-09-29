# Verified mode

A gate that passes when its rule is broken is worse than no gate at all: it
manufactures confidence. Proving otherwise means actually breaking the rule and
watching the gate fail, so that is what `--verify` does.

```sh
hullcheck --print-manifest . > .hullcheck.yml   # review it, add fixtures
hullcheck --verify .
```

## Control, then treatment

```mermaid
flowchart TD
    start(["declared rule"]) --> g{"gate declared?"}
    g -->|no| breach["BREACH<br/>no gate declared"]
    g -->|yes| f{"fixture_path?"}
    f -->|no| claim["HOLD, declared but not proven"]
    f -->|yes| copy["fresh scratch copy"]
    copy --> ctl["CONTROL<br/>run the gate, rule intact"]
    ctl --> ch{"finished?"}
    ch -->|"hung"| b1["BROKEN<br/>a hang is not a catch"]
    ch -->|"exit ≠ 0"| git{"gate reads git and<br/>copy has no repository?"}
    git -->|yes| unp["UNPROVABLE<br/>names the fix"]
    git -->|no| b2["BROKEN<br/>fails with the rule intact"]
    ch -->|"exit 0"| fix["write fixture_path<br/>(break the rule)"]
    fix --> trt["TREATMENT<br/>run the gate again"]
    trt --> th{"result"}
    th -->|"hung"| b3["BROKEN"]
    th -->|"exit ≠ 0"| hold["HOLD, proven"]
    th -->|"exit 0"| fake["FAKE<br/>passes with the rule broken"]
```

**Control:** run the gate on an unmodified copy. Without this, a gate that cannot run
at all exits non-zero and reads as one that works — exit 127 is indistinguishable
from a caught violation. The control is what makes this an experiment rather than a
hopeful guess.

**Treatment:** write `fixture_path` into the copy and run again.

| control | treatment | verdict |
|---|---|---|
| passes | fails | `HOLD` — proven |
| passes | passes | `FAKE` — a patch that is only paint |
| fails | — | `BROKEN` — it discriminates nothing |
| fails, and the gate reads git in a copy with no repository | — | `UNPROVABLE` |
| either hangs | — | `BROKEN` — a hang is not a catch |

A gate declared without a `fixture_path` is reported `HOLD` with the words *"gate
declared but not proven: add fixture_path to prove it fails when the rule is
broken"*. The wording must not let a reader mistake a claim for evidence.

## The manifest is authoritative

The reading is the manifest's rules **unioned** with discovery's, not the
intersection.

Intersecting made a proof worthless. A rule the scanner never produced was verified,
logged, and then absent from the report and from the coverage number — so declaring
an accurate link could not correct an inflated reading, and proving a gate need not
move the score.

A declared rule counts whether or not discovery found it, carrying its declared
statement, severity and gate. Rules only discovery found are still reported, because
unlogged surprises are the point. The changed denominator is announced:

```
hullcheck: .hullcheck.yml declares 4 rule(s) discovery did not find; they are counted
in this reading
```

Every declaration that reaches nothing is named — a typo'd `source:`, an id not in
the reading. The one thing it will not do is guess: where a declaration names no
`source:` and several rules share its id, nothing is changed and nothing is added.

## The scratch copy

```mermaid
sequenceDiagram
    autonumber
    participant H as hullcheck
    participant R as your repository
    participant C as scratch copy
    participant G as gate command
    H->>R: git ls-files: tracked + untracked, not ignored (or walk, outside git)
    H->>H: measure bytes and files
    alt over --max-copy or --max-files
        H-->>H: REFUSED, nothing copied
    else within limits
        H->>C: copy the file list
        opt needs_git
            H->>C: copy .git (file: pointer withheld, dir: core.worktree removed)
        end
        H->>G: run in C, git walled in
        G-->>H: control exit code
        H->>C: write fixture_path
        H->>G: run in C again
        G-->>H: treatment exit code
        H->>C: delete the copy
    end
    Note over R: never written to
```

Every fixture is applied inside a throwaway copy under the OS temp directory (or
`--scratch-dir`), removed afterwards. The read-only guarantee survives verified mode.

**What gets copied** is what git already knows about — tracked files plus untracked
files `.gitignore` does not exclude. Build output and ignored media are never copied.
Outside a git work tree, hullcheck falls back to walking the directory. A gitignored
subtree that lists nothing falls back to the walk too, rather than producing a
silently empty copy.

Always excluded: `node_modules`, `vendor`, `.venv`, `venv`, `dist`, `build`, `target`,
`.next`, `__pycache__`, `.terraform` — and `.git`, unless asked for.

**Nothing is written until the whole set has been measured.** A tree over the limit is
refused with its size, not half-copied:

```
hullcheck: REFUSED

  the files git tracks here weigh 41.6 GiB across 90210 files, over the
  --max-copy limit of 2.0 GiB.

  Copying it once per rule would very likely fill the disk, and a
  half-written copy proves nothing. Nothing was copied.
```

| flag | |
|---|---|
| `--scratch-plan` | measure what would be copied, and copy nothing |
| `--max-copy SIZE` | default `2GiB`; `0` removes the limit |
| `--max-files N` | default `200000`; `0` removes the limit |
| `--scratch-dir DIR` | put the copy on a volume with room |

**Each rule gets a fresh copy.** Reusing one would be faster and would let one rule's
fixture leak into the next rule's control run — which turns a proof back into a
guess.

## Gates that read git

`.git` is left out by default: it is often the largest thing in a repository and most
commands under test have no use for it. A gate that reads history, tracked-file state,
or whether the checkout is a worktree says so:

```yaml
    gate:
      run: "python check_skill_updates.py --range origin/main...HEAD"
      needs_git: true
```

A `.git` **directory** is copied, so the copy gets a repository of its own, with one
change: a `core.worktree` setting is removed from the *copy's* config. It is an
absolute path to the real checkout, and left in place, git in the copy worked on the
original files. A `git rm` in the copy deleted a real one.

A `.git` **file** (a linked worktree, or a submodule) is kept as a file, but its
pointer is withheld. The real pointer is an absolute `gitdir:` path to the original
repository, and copied verbatim it resolved: up to `222b267`, a committing gate
verified from a worktree wrote commits into the real repository and scored `FAKE`.
Now a tool that asks "am I in a worktree?" still sees yes, and git sees no repository.
A git-reading gate verified from a worktree is therefore `UNPROVABLE`:

```
UNPROVABLE  R-1  the gate reads git, and the scratch copy has no .git, so it fails
                 (exit 128) with the rule intact for a reason that says nothing about
                 the gate - this is a linked worktree or submodule, whose .git points
                 at the real repository; hullcheck withholds that pointer so nothing
                 under test can write to it - run from a standalone clone to prove this
```

To prove a git-reading gate, run `--verify` from a standalone clone.

Without `needs_git`, a git-reading gate that fails its control is reported
`UNPROVABLE`, naming the fix. `BROKEN` is a finding about the gate; this is a finding
about the experiment, and they do not share a word.

## What a command under test can reach

```mermaid
flowchart LR
    subgraph copy ["scratch copy"]
        cmd["gate or tool<br/>under test"]
        dotgit[".git<br/>(only with needs_git)"]
    end
    real[("real repository")]
    cmd -->|"works on"| dotgit
    cmd -. "GIT_DIR, GIT_INDEX_FILE… dropped" .-x real
    cmd -. "upward search stops at the copy" .-x real
    dotgit -. "worktree pointer withheld" .-x real
    dotgit -. "core.worktree removed" .-x real
```

Commands run through `sh -c` inside the copy, with the caller's environment, **except**:

- **The variables that tell git where a repository is** are dropped: `GIT_DIR`,
  `GIT_WORK_TREE`, `GIT_INDEX_FILE`, `GIT_COMMON_DIR`, `GIT_OBJECT_DIRECTORY`,
  `GIT_ALTERNATE_OBJECT_DIRECTORIES`. git sets some of them for hooks, and inherited
  they aim every git command at the real repository.
- **`GIT_CEILING_DIRECTORIES`** is set to the copy's parent, so git's upward search
  stops at the copy. A copy made under `--scratch-dir` inside another repository cannot
  find that repository.
- A variable the manifest sets or unsets on purpose (`env:` / `unset_env:`) is kept as
  declared: that is a condition, not a leak.
- `HULLCHECK=1` is set, so a tool can tell it is under test.

## Security

`--verify` runs commands the manifest declares. That is executing content from the
repository, by explicit opt-in, and `SECURITY.md` says so. Whoever can edit
`.hullcheck.yml` can run code wherever `--verify` or `--refusals` runs, **with the
caller's environment**. Treat them like `make test`: fine on a `pull_request` run, and
never on `pull_request_target` or any job that checks out untrusted code next to
secrets. See [[Continuous integration]].
