# Spec: Agent PC first-user guide v0.0.2

> Public copy. The full 3-doc is kept in the private project archive; in this copy internal host names, local and
> archive paths, chat channel and thread ids, vault item names, the kit's internal file names and the names the
> screenshot redaction hides are removed or replaced by generic words.

## Objective

Publish v0.0.2 of the Korean booklet 「에이전트 전용 PC 처음 사용자 안내서」. It has two forms: the HTML on GitHub
Pages and a PDF attached to a release. v0.0.2 corrects the factual problems that the final review of v0.0.1 found,
and it reduces what the public copy exposes.

The owner said "진행" (2026-12-04) after being shown the open items. Under the owner's delegation, the agent decides
each item and reports its choices.

## Sources of truth

- **What the PC actually does** = the setup kit's documentation. A copy is kept with the booklet's working files:
  the kit's main document, its install, delivery and known-pitfalls documents, and its per-OS setup. Every
  corrected statement is checked against it, and the result report cites the kit line for each one.
- **How the Slack assistant behaves** beyond the kit = the assistant's (OpenClaw's) own documented Slack behaviour,
  checked again at implementation time. A behaviour that cannot be confirmed in either source is written as an
  example ("예를 들어 이렇게 보입니다"), not as a guarantee.
- **The owner's dictated wording** stays verbatim wherever the owner gave exact text in the v0.0.1 work. This covers:
  - "AI에 맹신된 당신을 위해,";
  - "사람도 이미 누군가에게 하네스 당하고 있습니다";
  - the Dryforge sentences;
  - the closing line with tex02@naver.com.

## Changes (each is a requirement)

1. **RustDesk (R1).**
   - **Connection:** Use the RustDesk ID on the delivery card and RustDesk's default public service, as the kit's
     known-pitfalls document records. Remove every instruction to connect by direct IP: in the text, the captions,
     the tables and the remote-access figure `fig/C-remote.svg`. Remove any claim that RustDesk needs Tailscale.
   - **Tailscale:** Keep it for what the kit uses it for, the internal network for SSH and agents.
2. **Adopting Dryforge later (R2).** Keep the owner's advice to cut everything out and set up only Dryforge. The
   manuscript must say that `/dryforge:migration` is the safe way to do it, and must say exactly what it backs up and
   reviews, as the Dryforge 1.3.8 migration skill states. In particular, it must not claim that migration backs up
   all project documents if the skill backs up only the existing instruction files (`CLAUDE.md`, `AGENTS.md`).
   If the existing manuscript already says this correctly, leave it. Otherwise correct it; do not add a duplicate
   sentence.
3. **OS differences (R3).** Wherever the booklet names a tool, command, icon or browser that differs by OS, say which
   OS it applies to, as the kit does:
   - `bw-login` and `bw-as` are Windows (WSL) only; macOS and Linux use `bw login`;
   - the terminal icon shown is the Windows one;
   - Linux uses BrowserOS instead of ego.
   Each note is one short sentence or one table row.
4. **Power (R4).** State per OS what the kit does, following the kit's own lines:
   - Windows: what it turns off on AC power;
   - macOS: what it sets, and the screen-lock step it leaves as a manual step;
   - Linux: the sleep targets it masks, and the GNOME idle and lock settings where available.
   Keep the advice that agent PCs, laptops included, stay plugged in. Do not present sleep and screen lock as one
   setting.
5. **Slack (R5).**
   - **Mentions:** In a channel, the assistant answers when it is mentioned (the kit's install document).
   - **Visible progress:** Describe the eyes reaction, the thread status line and continuing a thread as the
     assistant's behaviour, under the second source-of-truth rule above.
   - **Remove:** the "결과만" phrasing and the removed mention sentence.
   - **Figure:** Keep the Slack thread figure consistent with the text.
6. **Two assistants (R6).** Present the two-assistant setup as one client's example ("예: 어떤 곳은 AI 비서를 둘
   둡니다"), never as part of every PC.
7. **Desktop folders (R7).** The kit creates only the manual shortcut, as its main document describes it. The three
   working folders are optional, and the user creates them if wanted. Do not confuse the two.
8. **Public exposure (R8), for v0.0.2.** In the v0.0.2 published copies, the Slack screenshot shows no real channel
   name and no person's name (the participant's name included). Redact them with the existing redaction tool, using
   neutral placeholder labels. tex02@naver.com stays, because the owner asked for it.

   The v0.0.1 release and the git history keep their earlier exposure. That is recorded in the result report, not
   rewritten.
9. **Version (R9).**
   - **Version string:** Every visible version string becomes `v0.0.2`: the cover, the builder, the print script's
     output name and the README.
   - **Delivery file:** `에이전트-전용-PC-처음-사용자-안내서-v0.0.2.pdf`.
   - **Public repository:**
     - `index.html` is the v0.0.2 HTML.
     - `agent-pc-guide-v0.0.2.pdf` replaces the tracked v0.0.1 PDF.
     - The README links both releases.
   - **Release:** The release `v0.0.2` is tagged at the merge commit of the publishing pull request and carries
     `agent-pc-guide-v0.0.2.pdf`. The release `v0.0.1` stays.

## Public-repository safety

The repository is public, so these hold for every commit and push:

- `.dryforge/` is added to `.gitignore` in the publishing branch.
- **The 3-doc:**
  - The full 3-doc and the work records are archived only in the booklet's private archive item, because they name
    internal hosts, paths, threads and vault items.
  - Sanitized copies of the three documents go into `docs/plans/261204-v002/` in this repository as the
    repository's record. They have the same content with internal host names, local paths, archive paths, chat
    channel/thread ids and vault item names removed or replaced by generic words. Everything that R8 redacts is
    removed too: the real channel names and every person's name that the redaction targets, including the name
    quoted in R8 and verification item 3. In the public copies these read "the participant's name" and "the channel
    names", so the plans do not republish what the screenshot hides. The pre-push reviewer checks this.
- **Public-file allowlist** for the branch: `.gitignore`, `index.html`, `agent-pc-guide-v0.0.2.pdf` (and the
  removal of `agent-pc-guide-v0.0.1.pdf`), `README.md`, and `docs/plans/261204-v002/{handoff,spec,plan}.md`.
- **Before the first push:** an independent reviewer and gitleaks check what will be published. A finding from
  either blocks the push. The gate runs again whenever the branch changes. It covers:
  - every commit in `origin/main..HEAD`, not only the net diff;
  - the images embedded in the HTML;
  - the exact PDF to be published.

  The reviewer looks for internal names, unredacted screenshots and secrets.

## Out of scope

- Grammar changes to the owner's dictated sentences.
- New chapters or figures beyond what R1–R8 need.
- Resending the email.
- Changing the kit.
- Deleting or editing the v0.0.1 release.

## Edge cases

- **The kit conflicts with the owner's dictated text:** keep the owner's sentence. Add a short factual note only if
  the conflict would make a reader do something wrong.
- **A fact cannot be verified:** remove the claim rather than guess, and list it in the result report.

## Required verification

1. The HTML builds and prints to PDF with the existing builder and print script.
   - The print checks report no missing figures.
   - They report no new wrap warnings beyond the five known table-cell wraps of v0.0.1.
2. The result report has a table with one row per requirement R1–R8: the changed section and the grounding source
   line. The changed PDF pages are rendered and looked at.
3. A search of the built HTML text finds none of these: a real Slack channel name from the screenshot, the
   participant's name, the removed mention sentence, a direct-IP RustDesk instruction, or a stray `v0.0.1` except deliberate
   links to the earlier release. The redacted screenshot is inspected visually.
4. After publishing:
   - Pages answers 200 and serves v0.0.2.
   - Both release PDFs answer 200.
   - The downloaded v0.0.2 asset's SHA-256 equals the local PDF's.
   - Both README links resolve.
5. The v0.0.2 PDF is in the Downloads folder of the owner's laptop. If the laptop is unreachable, report it.
6. Archive:
   - The v0.0.2 sources, outputs and the 3-doc are added to the booklet's archive item through the archive's write
     path, with SHA-256 verified and index registration.
   - The archive item's resume notes are updated with the version, the decisions and the remaining open items.
   - The build machine keeps the reusable set and deletes the trial files, as in the v0.0.1 finish.
   - One short rebuild after the clean-up proves the work can be resumed.
