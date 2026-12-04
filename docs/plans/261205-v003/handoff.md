# Handoff: guide v0.0.3

> Public copy. The full 3-doc is kept in the private project archive; in this copy internal host names, local and
> archive paths, chat channel and thread ids, vault item names, the real machine names that the old examples used and
> the names the screenshot redaction hides are removed or replaced by generic words.

| Document | Role |
|---|---|
| `spec.md` | What changes and how it is verified (ground truth). |
| `plan.md` | Tasks, gates and the post-`go` order. |

## Execution shape

T1, T2 and T3 run in sequence inside `go`. After that, the post-`go` steps run in the order the plan gives.

This repository is the fresh clone of the new public `dalsoop/agent-pc-guide`. Never publish from the older local
clones: their `origin` is the private archive.

## Hard gates

- **Public repository.** Follow spec "Public-repository safety" in full. Nothing outside the allowlist is published,
  and the pre-push gate must pass.
- **Owner's text.** The owner's dictated sentences are not reworded.
- **Read-only inputs.** The kit is read-only.
- **Browser.** Use fresh, named agent-browser task spaces and finish each one. Never answer a browser update dialog.
- **Archive writes.** Write only through the archive's own guard, write lock and index, and keep out of its quiet
  window.
- **Shell.** Run one simple command per call. Compose in scripts in a scratch folder.
- **Tests.** Add no test files.
- **GitHub writes.** Use the publishing token from the vault, handed to each command without being printed.
- **Thread.** Post milestones and the finish line in the booklet's task thread. No redacted values go there.

## Intent

The owner said "고쳐봐 그럼". The agent decided:
- R1 keeps an installer contact but drops any support promise, as the kit does.
- R2 uses new example names, checked against the real equipment lists.
