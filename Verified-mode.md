# Verified mode

A gate that passes when its rule is broken is worse than no gate at all: it
manufactures confidence. Proving otherwise means actually breaking the rule and
watching the gate fail, so that is what `--verify` does.

```sh
hullcheck --print-manifest . > .hullcheck.yml   # review it, add fixtures
hullcheck --verify .
```

## Control, then treatment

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
| fails, and the gate reads git in a copy with no `.git` | — | `UNPROVABLE` |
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

`.git` is copied verbatim, including the case where it is a *file* rather than a
directory. Rewriting that pointer to reach the original repository would let a command
under test write into the repository hullcheck is reading — not a trade worth a
verdict. A linked worktree therefore arrives with a gitdir that goes nowhere: enough
for a tool that asks whether it is in a worktree, not enough for one that reads
history, which then fails honestly.

Without `needs_git`, a git-reading gate that fails its control is reported
`UNPROVABLE`, naming the fix. `BROKEN` is a finding about the gate; this is a finding
about the experiment, and they do not share a word.

## Security

`--verify` runs commands the manifest declares. That is executing content from the
repository, by explicit opt-in, and it is documented as such in `SECURITY.md`.
