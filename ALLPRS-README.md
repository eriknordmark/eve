# pr6338-allprs

Integration branch for building and testing lf-edge/eve#6338 (EROFS for
EVE-k) with related open PRs. Not for merge.

Base: lf-edge/eve master 95bc8e957 (includes #7399).

| Order | PR | Head | Commits |
|---|---|---|---|
| 1 | lf-edge/eve#6338 | d8979d350 | 13 |
| 2 | rucoder/eve#6 (snapshotter test fixes) | 0f25313c2 | 3 |
| 3 | lf-edge/eve#7411 | 704e7df23 | 1 |
| 4 | lf-edge/eve#7408 | 9f1a4fc84 | 3 |
| 5 | lf-edge/eve#7409 | 44f16aa02 | 1 |
| 6 | lf-edge/eve#7393 | b008e64c8 | 1 |

The replayed #7411 commit differs from the PR in one test,
TestFirstBootDeploysAfterRestart: under #6338 the FSM waits for the update
commit and imports images before it starts k3s, so the test's events
follow that order.

Build EVE-k with the hwe kernel: the core kernel has no EROFS.
