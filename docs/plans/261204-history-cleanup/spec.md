# Spec: remove the earlier exposure from the public guide repository

> Public copy. The full 3-doc is kept in the private project archive; in this copy internal host names, local and
> archive paths, chat channel and thread ids, vault item names, the old commit ids and everything the cleanup removes
> are left out or replaced by generic words.

## Objective

The public GitHub repository `dalsoop/agent-pc-guide` still exposes, through its v0.0.1 release and git history:

- real Slack channel names and a person's name (the v0.0.1 screenshot and text);
- a sentence about the assistant's mention behaviour that v0.0.2 removed (this document does not quote it);
- the owner's personal Google address as author and committer of one commit.

The owner said "정리해야지" (2026-12-04) after being told this. Goal: nothing publicly reachable under
`dalsoop/agent-pc-guide` carries that exposure any more, while v0.0.2 stays published at the same addresses. We claim
removal only from GitHub-hosted public paths we verify. Copies outside our control are recorded as residual risk.

## Decided method

The global rules settle the method: main is never force-pushed; a reversible path is preferred; no token is created.
The repository has no forks, one star and no subscribers.

1. **Back up first.** A mirror clone of the old repository and both release assets go into a history folder of the
   booklet's private archive item, through the archive's write path. Each file is verified by SHA-256 and registered
   in the archive index.
2. **Stage the replacement locally and review it** before touching GitHub:
   - The replacement is a fresh local repository with no ancestry from the old one.
   - Its content is the v0.0.2 tree (`main` at the earlier v0.0.2 merge): `index.html`, `agent-pc-guide-v0.0.2.pdf`,
     `README.md` without the v0.0.1 release link, `.gitignore`, `docs/plans/261204-v002/`, plus sanitized copies of
     this cleanup 3-doc in `docs/plans/261204-history-cleanup/`. Sanitized means these are removed:
     - internal hosts, local and archive paths, chat ids and vault item names;
     - every original redaction target: the real channel names, the person's name, the removed mention sentence,
       the personal address, and the old commit ids.
   - Commits the agent authors use the GitHub noreply identity `dalsoop <264407566+dalsoop@users.noreply.github.com>`
     as author and committer. GitHub-generated metadata (the repository's initial commit, the merge commit's
     `noreply@github.com` committer) is allowed.
   - An independent reviewer and gitleaks check the whole staged tree before it is published, including the PDF text
     and the images. They check it against every original redaction target and against personal addresses.
3. **Baseline the exposure.** Fetch these anonymous URLs (no credentials) and record which answer 200:
   - the commit pages and `.patch` for the two v0.0.1 commits, by full SHA;
   - raw files at those SHAs;
   - codeload archives at those SHAs and at `v0.0.1`;
   - the v0.0.1 release page and its asset;
   - the Pages URL of the v0.0.1 PDF, if one exists.
4. **Make the original private, keeping its name.** Then confirm that anonymous requests to the baseline URLs no
   longer return the content. If making it private fails, stop: nothing is renamed and nothing is republished.
5. **Retarget the local remotes.** The canonical local clone and its linked worktrees share one `origin`. Point it at
   the archive name `dalsoop/agent-pc-guide-v001-history`, and check both the fetch and the push URLs. This must
   happen before the name is reused, so a later push from those clones cannot republish the old history.
6. **Rename the private original** to `agent-pc-guide-v001-history`. It stays private, with its history, its
   releases and its v0.0.2 work branch intact.
7. **Create the new public `dalsoop/agent-pc-guide`.**
   - It is created **private**, with GitHub's own repository initialization (`auto_init`, a README written by
     GitHub), so the agent never pushes to main. The staged content commit is rebased onto that actual root commit.
     It arrives as a reviewed pull request and is merged with `gh pr merge` while the repository is still private.
   - While it is private, every reachable commit's author and committer (GitHub's root and merge commits included)
     and the final tree are checked against personal addresses and every original redaction target. Only after
     these checks pass is it made public; then Pages is enabled and the release is created. If a check fails, it
     stays private, and the failure is reported.
   - Pages is enabled from main, root folder (the old setting: `main:/`, no CNAME; recheck it just before cutover).
   - The release `v0.0.2` is tagged at the merge commit and carries the same PDF bytes (SHA-256 `1bf62bd1…064e00`).
   - No v0.0.1 release exists there.

## Rejected alternatives

- Force-pushing a rewritten main: the global rule forbids it.
- Deleting the old repository: it cannot be undone.
- Deleting only the v0.0.1 release: the exposure in the history would stay.

## Edge cases

- **A token permission is denied:** stop at that step, do nothing after it, and report. Do not create or widen tokens.
- **Content is still served** after step 4 or after the cutover, through a cache, raw or codeload:
  - keep the archive private;
  - check again after the cache expires, within one hour;
  - report what persists, so the owner can decide whether to contact GitHub Support. The agent does not contact them.
  - Never claim global erasure.
- **The site is down** between steps 4 and 7: this is expected and short. Report the time it was down.

## Residual risk (recorded)

- Third-party mirrors and archives, such as GH Archive event data.
- PDFs already sent by mail.
- The copies on the owner's laptop.
- The one star on the old repository does not carry over.

## Required verification

1. The original is private under its new name, and its commits, both releases and its v0.0.2 work branch are intact
   (checked with credentials).
2. The new public repository:
   - has no ancestor from the old history;
   - no reachable commit carries a personal address: agent-authored commits use the noreply identity, and GitHub
     generated the rest;
   - its tree equals the reviewed staged tree.
3. Pages answers 200, its deployment revision is the merge commit, and the served HTML is byte-identical to the
   v0.0.2 HTML. The v0.0.2 asset answers 200, and its SHA-256 matches.
4. After the cutover, every baseline URL is fetched again under both repository names, following redirects, without
   credentials. None returns the old content.
5. The local `origin` remotes point at the archive name, for both fetch and push.
6. The archive backup is verified and indexed, and the archive item's record and resume notes describe the new layout
   and the private history repository.
