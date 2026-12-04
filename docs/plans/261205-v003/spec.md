# Spec: Agent PC first-user guide v0.0.3

> Public copy. The full 3-doc is kept in the private project archive; in this copy internal host names, local and
> archive paths, chat channel and thread ids, vault item names, the real machine names that the old examples used and
> the names the screenshot redaction hides are removed or replaced by generic words.

## Objective

v0.0.3 closes the two items left open after v0.0.2. The owner said "고쳐봐 그럼" on 2026-12-05.

## Changes (requirements)

1. **Contacting the installer (R1).** Only the last troubleshooting step may still name the installer, and only as the
   contact when the reader is stuck. The kit's recipient manual does the same: `delivery.md` says "what to do when
   stuck with the installer contact".
   - The text must also follow the kit's limit: the installer has no role after delivery. That means no maintenance,
     updates, remote support or re-provisioning, and "no remote-support promise".
   - Rewrite the step so that it asks the reader to tell the installer the device name, the delivery date and the
     symptom, without promising remote support, repair or a fix.
   - Remove "원인을 더 빨리 찾을 수 있습니다" and any other wording that implies the installer will investigate.
   - `always-on.md` §3.2 (the line that asks the reader to ask the installer before turning a program off) becomes
     an instruction the recipient follows alone: do not turn off or disable these programs, and when unsure leave
     them as they are. It no longer asks for the installer's approval.
   - The troubleshooting contact is a notification only, with no expectation of support.
   - The other mentions of the installer, in the intro and the handover chapter, stay. They describe setup and
     handover, which the kit covers.
2. **Example device names (R2).** The old example device names were real machine names of the people who made the
   booklet. The naming rule's further examples follow the same series and are replaced with it.
   - Known places: `booklet.md` lines 58, 63, 65 (the figure's alt text), 157 and 462, and `fig/H-network.svg`.
     Replace them in all of these, and in any other place a search of the manuscript, the figures and the built HTML
     finds.
   - `fig/H-network.svg` is the authoritative source of that figure: no generator makes it. Its preview script only
     makes a preview. Edit the SVG text directly, and keep the layout.
   - The new names follow the same naming rule: model letters plus a number. The further series examples are
     replaced too, but they are not claimed to be real machines.
   - The new names must match no machine name in the makers' equipment lists: the equipment ledger, the current
     machine list and, as an extra check for older names, the retired machine list at its final revision. Read each
     from a fresh fetch of its origin, check that origin first, and record the revision used. If the ledger or the
     current machine list cannot be read at a current revision, stop before choosing names.
   - The rule text stays the same. Only the example values change.
3. **Version (R3).** Every visible version string becomes `v0.0.3`. This covers the cover, the builder, the print
   script's output name and the README.
   - The PDF is `agent-pc-guide-v0.0.3.pdf`, replacing the tracked v0.0.2 PDF.
   - The local delivery file is `에이전트-전용-PC-처음-사용자-안내서-v0.0.3.pdf`.
   - The release `v0.0.3` is tagged at the merge commit, after that SHA is verified. Its asset is the exact PDF the
     pre-push gate reviewed, checked by SHA-256. The release `v0.0.2` stays.
   - The README links both releases. Deliberate links to the earlier release are historical text. Every other
     visible version string must read `v0.0.3`.

## Unchanged rules from v0.0.2

- The owner's dictated sentences are not reworded.
- tex02@naver.com stays.
- The Slack screenshot stays redacted.

## Public-repository safety

This is the same as v0.0.2, applied to the new repository `dalsoop/agent-pc-guide`.

- **Allowlist.** The branch changes only `index.html`, the PDF (add v0.0.3, remove v0.0.2), `README.md` and
  `docs/plans/261205-v003/{handoff,spec,plan}.md`. The plans are sanitized copies: internal hosts, local and archive
  paths, chat ids, vault item names and every redaction target are removed.
- **Commit identity.** Agent commits use `dalsoop <264407566+dalsoop@users.noreply.github.com>`.
- **Before the first push.** An independent reviewer and gitleaks check every commit in `origin/main..HEAD`, the
  embedded images and the exact PDF. They check against the redaction targets and personal addresses.
  - The account's public display name in GitHub-generated merge metadata is allowed (ruled 2026-12-04).
  - tex02@naver.com is allowed.
  - A finding blocks the push. The gate runs again if the branch changes.
- **Local clones.** Local clones of the old repository point at the private archive. Publish only from the fresh
  clone of the new repository.

## Required verification

1. Build and print. The print checks show no missing figures and no wrap warnings beyond the known ones.
2. Render the changed pages and look at them.
3. A text search of the built HTML finds no old example names and no "원인을 더 빨리". It also finds no stray
   `v0.0.2`, except deliberate release links.
4. After merge:
   - Pages answers 200, and the served HTML is byte-identical to the built HTML.
   - The v0.0.3 asset answers 200, and its SHA-256 matches the built PDF.
   - The v0.0.2 release still answers 200.
   - The README links resolve.
5. The PDF is in the owner's copies folder on the owner's laptop. If that laptop is unreachable, report it.
6. Archive:
   - The v0.0.3 sources, outputs and full 3-doc are added to the booklet's archive item through the archive's write
     path. SHA-256 is verified and index registration is done. The resume notes are updated.
   - Then the build machine is cleaned as before: the reusable set is kept, trial files are deleted.
   - Delete the leftovers of the history cleanup on the build machine: the private redaction-target list and the
     old-history mirrors under the v0.0.2 scratch folder.
     - First make an exact inventory: path, size and kind (bare mirror, bundle, plain file or git working copy).
     - Delete an item only if its content is in the archive backup with a matching SHA-256 that you read back.
     - Never delete a git working copy unless it passes the strict working-copy rule of the agent instructions. The
       canonical local clones are not in scope and are kept.
     - Keep anything that fails a check, and report it.
     - The private redaction-target list is a review input. Delete it only after the last publication check
       (item 4) has passed.
     - The inventory goes only into the private archive record. Nothing about these items goes into public files or
       chat.
   - A short rebuild then proves the work can resume.
