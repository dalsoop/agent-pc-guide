# Handoff: clean public history of the guide repository

> Public copy. The full 3-doc is kept in the private project archive; in this copy internal host names, local and
> archive paths, chat channel and thread ids, vault item names and commands, the old commit ids and everything the
> cleanup removes are left out or replaced by generic words.

| Document | Role |
|---|---|
| `spec.md` | Goal, method, verification (ground truth). |
| `plan.md` | Ordered steps and gates. |

## Hard gates

- Never delete the old repository. Never force-push. Never create or widen GitHub tokens. Use the existing
  repository token from the vault, handed to each command without being printed.
- Order is binding (spec "Decided method"):
  1. the backup is verified;
  2. the replacement is staged and reviewed;
  3. the exposure is baselined;
  4. the original is made private and anonymous denial is confirmed;
  5. the local remotes are retargeted;
  6. the original is renamed;
  7. the new repository is created and filled through a pull request.

  If making the original private fails, everything after it stops.
- Never republish the old history to restore service.
- The new repository's content passes an independent reviewer and gitleaks before the first push. Commits use the
  GitHub noreply identity.
- Archive writes go only through the archive's own guard, write lock and index (the method of the v0.0.1 and v0.0.2
  archive jobs), and stay out of the archive's quiet window.
- Shell: one simple command per call; compose in scripts in a scratch folder.
- Milestones and the finish line go to the booklet's task thread.

## Intent

The owner said "정리해야지". The method (rename to private plus a new clean public repository) is the agent's choice
under the owner's delegation, for the reasons in the spec.
