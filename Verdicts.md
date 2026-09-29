# Verdicts

The words matter: they are what people repeat, and they come from the hull metaphor.

## On a rule

| verdict | meaning | reachable |
|---|---|---|
| `HOLD` | the rule has a gate, and something runs | always |
| `BREACH` | the rule is stated and nothing runs on it | always |
| `FAKE` | a gate exists and passes **even when its rule is broken** | verified mode only |
| `BROKEN` | the gate fails whether or not the rule is broken, so it discriminates nothing | verified mode only |
| `UNPROVABLE` | hullcheck could not build the conditions, so it reached no verdict about the gate at all | verified mode only |

`FAKE` is worse than `BREACH`, because it manufactures confidence. `BROKEN` is usually
a command that cannot run at all — and without a control run it is indistinguishable
from a gate that works. An always-red gate gets disabled by the third person who hits
it.

`UNPROVABLE` is a finding about the *experiment*, not about the gate. A gate invoked
as `git log --oneline origin/main...HEAD` fails its control run in a copy with no
`.git`, and calling that `BROKEN` would be a verdict hullcheck did not earn. The same
holds with `needs_git` from a linked worktree, whose pointer to the real repository is
withheld on purpose. See [[Verified mode]].

Only `HOLD` counts as covered.

## On a gate

`UNLOGGED` — the gate runs and enforces nothing anyone wrote down. Not a failure:
often it is a rule that exists in someone's head and never made it into a document.
It is the one output that finds rules rather than measuring them.

## On a refusal

| verdict | meaning |
|---|---|
| `REFUSES` | proven: worked normally, then stopped in the declared way under the condition |
| `PROCEEDS` | it ran anyway under a condition it claims to refuse — a silent downgrade |
| `BROKEN` | it failed either way, or it failed differently from the way it declared |
| `UNPROVABLE` | the condition could not be created, so the tool was never put in it |

`PROCEEDS` is the finding this audit exists for, which is exactly why `UNPROVABLE` had
to exist beside it. A refusal that turns on a git fact cannot fire in a copy with no
`.git`; reporting `PROCEEDS` there sends someone to fix a check that is correct and
load-bearing.

`UNPROVABLE` is **not a pass**: `--refusals` exits 1 on it. A green build on a claim
nothing tested is the same silent downgrade the audit is for.

## On an artifact

| verdict | meaning |
|---|---|
| `RECORDED` | a record exists and every required field is filled |
| `INCOMPLETE` | a record exists but does not answer |
| `MISSING` | no record at all |

## When there is no denominator

`UNKNOWN`, exit 2. A repository that states no rules is not 100% covered; it has
nothing to be covered *of*, and reporting a percentage would be a lie. The same
refusal applies when `--refusals` finds no declared refusal and when `--provenance`
finds no declared scheme.
