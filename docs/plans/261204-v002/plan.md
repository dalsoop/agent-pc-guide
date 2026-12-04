# Plan: guide v0.0.2

> Public copy. The full 3-doc is kept in the private project archive; in this copy internal host names, local and
> archive paths, chat channel and thread ids and vault item names are removed or replaced by generic words.

The booklet's working folder is on the build machine; the figure generators and the read-only kit copy sit next to
it. The archive item's resume notes describe the build.

Inside `go` the tasks edit, build and check, then commit the published copies on the branch. After `go`, the owning
sub-agent does the rest: the pre-push safety review, the pull request and merge, the release, the live checks,
delivery and the archive.

## T1 — Manuscript corrections and versions (R1–R7, R9 text)
- **Work targets:** these files have this task as their only writer:
  - `compose/intro.md`, `compose/booklet.md` and `compose/always-on.md`;
  - `compose/fig/C-remote.svg` and its generator, if one exists (R1);
  - the Slack thread figure, only if its text conflicts with R5;
  - the version strings in the HTML builder and the output name in the print script.
- **Thinking-base:** the kit is the authority (spec "Sources of truth"). The owner's dictated sentences are never
  reworded.
- **Gate:** a table with one row per requirement, giving the changed section and its grounding line.

## T2 — Screenshot redaction (R8)
- **Work targets:** the Slack screenshot's redaction spec and the regenerated `slack-channel-redacted.png`.
  The unredacted original stays local and is never committed.
- **Gate:** visual inspection of the redacted image; no channel name or person's name can be read.

## T3 — Build and check
- **Work targets:** the built HTML and PDF in the working folder's `out/`.
- **Gate:** spec "Required verification" items 1–3, checked on the built output.

## T4 — Published copies on the branch
- **Work targets:** in this repository:
  - replace `index.html` with the v0.0.2 HTML;
  - replace the tracked PDF with `agent-pc-guide-v0.0.2.pdf`;
  - update the README, linking both releases.
- **Gate:** the files changed by the branch's commits are a subset of the public-file allowlist (spec
  "Public-repository safety") without the `docs/plans/` copies, and gitleaks finds nothing on the commit range
  `origin/main..HEAD`.

T1–T3 change files outside the repository, so `go` runs them one after another (no diff to merge) and each one
captures its evidence in its report. `go`'s branch setup commits the `.gitignore` entry `.dryforge/`; T4 does not
touch `.gitignore`.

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
    risk: MECHANICAL
  - id: T4
    depends: [T3]
    risk: NONE
regen_barriers: []
```

## After `go` (owning sub-agent, in order)

Each step uses what the step before it produced.

1. Add the sanitized 3-doc copies to `docs/plans/261204-v002/` on the branch (spec "Public-repository safety").
   Check that the branch's changed files are now exactly the full allowlist. Then an independent reviewer reads
   every commit in `origin/main..HEAD` (the sanitized plans included), the images embedded in the HTML and the
   exact PDF to be published, and gitleaks scans that range. A finding blocks the push. If the branch changes
   afterwards, this gate runs again.
2. Push the branch, open the pull request, check it, and merge it with `gh pr merge`. Use the publishing token from
   the vault.
3. Create the release `v0.0.2` at the merge commit, with the PDF attached.
4. Run the live checks of spec items 4 and 5: Pages, both releases, the asset hash and the README links, then copy
   the PDF to the owner's laptop.
5. Archive as spec item 6: the archive item, its resume notes, the clean-up on the build machine and the rebuild
   proof.
6. Post the finish line in the task thread.
