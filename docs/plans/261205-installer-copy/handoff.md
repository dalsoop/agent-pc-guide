# Handoff: Correct the Dryforge documentation heading

| Document | Role and conflict resolution |
|---|---|
| `spec.md` | Binding published behavior and evidence; wins on scope or content conflict. |
| `plan.md` | Work targets and scheduling; may change without widening the spec. |
| `handoff.md` | Execution boundaries and hard gates. Existing implementation is a reference, not authority over the spec. |

## Execution shape and hard gates

One existing-project `go` run from the fresh public clone at the current `origin/main`; one task owns the isolated source copy and both generated outputs. Follow the established process described under `docs/plans/261205-v003/` for generation, public review, PR merge, release, distribution, and archive. Do not merge or push directly to `main`. Require independent review and gitleaks of the exact public changes and the PDF before the first push and again if the branch changes. Do not publish internal paths, private identifiers, credentials or any redaction targets. Keep the gate intact. Use the established credential-handling path without observing credential material and use named agent-browser spaces on the permitted machine for page/print checks. Do not observe any credential-bearing page or add test files. Archive only through the approved guarded, locked and indexed write path outside quiet windows.

Preserve the Korean edition and avoid recasting the existing installer role or the owner’s other words. The agent chose the descriptive title and a dedicated patch edition rather than silently replacing an existing release. The existing v0.0.3 link is the reason to retain the old tracked PDF alongside the corrected edition.
