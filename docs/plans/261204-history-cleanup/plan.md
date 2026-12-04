# Plan: clean public history

> Public copy. The full 3-doc is kept in the private project archive; in this copy internal host names, local and
> archive paths, chat channel and thread ids, vault item names and the old commit ids are left out or replaced by
> generic words.

The work is external: GitHub, the private archive and a fresh local repository. `go` runs T1 and T2. They are
independent of each other; each has no diff in the working copy, so `go` runs them one after another and captures
their evidence. The cutover starts only when both gates have passed.

After `go`, the steps run in the order the spec gives, because each one depends on the state the previous one leaves:

- the backup and the staged replacement come before any change;
- the original is made private before it is renamed;
- the local remotes are retargeted before the name is reused;
- the name is free before the new repository is created.

## T1 — Back up (spec step 1)
- **Work:** a mirror clone and both assets go into a history folder of the archive item.
- **Gate:** SHA-256 verified, and the files are registered in the archive index.

## T2 — Stage and review the replacement (spec step 2)
- **Work:** a fresh local repository in a scratch folder with the content and identity of spec step 2: one content
  commit on a branch, to be rebased onto GitHub's initial commit at cutover.
- **Gate:** an independent reviewer (a sub-agent that did not author it) and gitleaks pass the whole staged tree,
  including the PDF text and images, against every original redaction target.

## Execution Graph

```yaml
tasks:
  - id: T1
    depends: []
    risk: MECHANICAL
  - id: T2
    depends: []
    risk: RISKY
regen_barriers: []
```

## After `go` (owning sub-agent, in order)

1. Baseline the anonymous URLs (spec step 3).
2. Make the original private, and confirm anonymous access is denied (spec step 4). If this fails, stop.
3. Retarget the local remotes (spec step 5).
4. Rename to the archive name (spec step 6).
5. Create the repository **private** with `auto_init` (spec step 7).
   1. Rebase the content commit onto its root. If the rebase changed anything besides the parent, re-run the step-2
      gate.
   2. Push the branch, open the pull request, review it, and merge it with `gh pr merge`, all while the repository
      is private.
   3. Check every reachable commit's author and committer, and the final tree. If a check fails, stop with the
      repository still private.
   4. Make the repository public, then enable Pages and create the release `v0.0.2`.
6. Verify spec items 1–5.
7. Update the archive item's record and resume notes, then read them back. This is spec item 6.
8. Post the finish line.
