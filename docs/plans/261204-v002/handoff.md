# Handoff: guide v0.0.2

> Public copy. The full 3-doc is kept in the private project archive; in this copy internal host names, local and
> archive paths, chat channel and thread ids, vault item names and the names the screenshot redaction hides are
> removed or replaced by generic words.

## Document roles

| Document | Role |
|---|---|
| `spec.md` | What v0.0.2 changes and how it is verified. Ground truth; wins on conflict. |
| `plan.md` | Tasks, work targets and gates. |
| `handoff.md` | Constraints and execution shape. |

## Execution shape

T1 → T2 → T3 → T4 run in sequence, as the Execution Graph says: T1–T3 change files outside the repository, so `go`
runs them one after another. T4 stages the published copies on the branch. Most work targets are outside this repository, in the booklet's working folder on
the build machine. Only the files on the public-file allowlist change here (spec "Public-repository safety"). The full 3-doc is
archived in the private project archive; only sanitized copies go into `docs/plans/261204-v002/` here. After `go`, the steps listed at the end of the plan run in order.

## Hard gates

- This repository is public. Never commit or push any of these:
  - the unredacted screenshots;
  - internal host names or vault item names;
  - kit internals beyond what the booklet itself says;
  - the unsanitized 3-doc or the records;
  - any secret.

  Before the first push, an independent reviewer and gitleaks must pass (spec "Public-repository safety").
- The owner's dictated sentences are not reworded (spec "Sources of truth").
- The kit copy is read-only for this work.
- Printing uses the agent browser's task spaces: create a fresh named space and finish it afterwards. Never answer
  a browser update dialog and never run the browser's upgrade command.
- Archive writes only through the archive's own guard, write lock and index, as the v0.0.1 archive job did. The
  archive's quiet window and protect list apply.
- Shell: one simple command per call; compose in scripts in a scratch folder. Scratch only in the scratch folder.
- No test files.
- Milestone lines go to the booklet's task thread, and the run ends with a `[마무리]` finish line.

## Intent captured while authoring

The owner gave "진행" to close the open items. The agent decided them as the spec states. The owner's dictated
wording stays even where a reviewer called it ungrammatical. tex02@naver.com stays public because the owner asked
for it.
