# Plan: guide v0.0.3

> Public copy. The full 3-doc is kept in the private project archive; in this copy internal host names, local and
> archive paths, chat channel and thread ids, vault item names and the real machine names that the old examples used
> are removed or replaced by generic words.

The booklet's working folder on the build machine holds the manuscript, the builders and the figures; the archive
item's resume notes describe the build.

T1 and T2 are external-only: they change files outside this repository. `go` runs them in sequence. As `go`'s
contract requires, each ends with an empty completion commit whose message only says which task finished, for
example "T1: manuscript corrections done". The evidence stays private, in the archive record and in the scratch
folder.

T3 commits the published copies. No commit message names internal hosts, paths or redaction targets; the pre-push
gate checks the messages too.

## T1 — Manuscript and figure (R1, R2, R3 text)
- **Work targets:**
  - `compose/booklet.md` and `compose/always-on.md`;
  - `compose/fig/H-network.svg` (authoritative, edited directly);
  - the version strings in `build_v4.py` and `print_v4.js`.
- **Thinking-base:**
  - R1 rests on the kit's `delivery.md` (lines 6–7, 30–33).
  - R2's "no match" rests on the equipment lists at the recorded current revisions.
- **Gate:** a private table with one row per change: the changed text and its grounding, the equipment-list revisions
  used, and a search showing that no old example name remains in the manuscript, figures or alt text.

## T2 — Build and check
- **Work targets:** the built HTML and PDF.
- **Gate:**
  - spec verification items 1–3;
  - a render of the network figure's page and the troubleshooting page, looked at.

## T3 — Published copies on the branch
- **Work targets, each explicit:**
  - `index.html` = the built HTML;
  - add `agent-pc-guide-v0.0.3.pdf` = the built PDF;
  - remove `agent-pc-guide-v0.0.2.pdf`;
  - `README.md` = v0.0.3, linking both releases.
- **Gate:**
  - the changed files are a subset of the allowlist (without the plans);
  - gitleaks passes on `origin/main..HEAD`;
  - the PDF's SHA-256 is recorded for the release step.

## Execution Graph

```yaml
tasks:
  - id: T1
    depends: []
    risk: MECHANICAL
  - id: T2
    depends: [T1]
    risk: MECHANICAL
  - id: T3
    depends: [T2]
    risk: NONE
regen_barriers: []
```

## After `go` (in order; each step uses the previous one's result)

1. Commit the sanitized plans. Check the full allowlist. Run the pre-push gate: an independent reviewer and gitleaks
   over every commit, the embedded images and the exact PDF.
2. Push, open the pull request, and merge it with `gh pr merge`. Verify the merge SHA.
3. Create release `v0.0.3` at that SHA. Its asset is the reviewed PDF, and its SHA-256 must match.
4. Run the live checks (spec item 4). Then deliver to the owner's laptop (item 5).
5. Archive. Then do the build-machine clean-up, including the history-cleanup leftovers with their inventory and
   archive hash read-back. Then run the rebuild proof (item 6).
6. Post the finish line.
