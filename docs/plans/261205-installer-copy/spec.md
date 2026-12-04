# Spec: Correct the Dryforge documentation heading

## Objective and reader behavior

- **R1.** Rename the single Dryforge subsection from `설치관리자가 마음에 들어 하는 점` to `Dryforge의 문서 정리 원칙`. The new heading tells readers what follows: where documents belong and what earns a sentence its place. It removes the awkward framing without changing the installer’s stated reasons for using Dryforge in the preceding section.
- **R2.** The Korean web edition and current PDF must show the same corrected heading. Publish the correction as v0.0.4 through the established source-to-HTML/PDF route, and make the README point to this edition. Keep the exact v0.0.3 GitHub blob URL from the request working by retaining the historical PDF on `main`; do not alter its bytes, tag, or release. Keep the v0.0.2 release as well. Keeping this cited PDF is a bounded compatibility choice, not a new general retention rule.
- **R3.** Deliver and archive the verified edition using the guide’s existing verified delivery/archive routes, and keep an independently reproducible source set. The public plan copy contains no private paths, internal identifiers, or redaction targets.

## Scope, invariants, and external interface

No changes to body copy, the surrounding headings, figures, document structure. Version marks and release links may change as required by R2. There is one heading at the existing location, the same HTML structure, and no API or behavior change. Public outputs are `index.html`, `agent-pc-guide-v0.0.4.pdf`, the current README links, and the release asset `agent-pc-guide-v0.0.4.pdf` under tag `v0.0.4` on the verified merge SHA. If the authoritative manuscript or the established verification route cannot be verified, or v0.0.4 is already used by another publication, stop the affected publication before overwriting anything. Resolve changed public base content only through a reviewed diff on the effective head.

## Required verification

- Build and print with the established runners. Compare HTML to the published base for heading and version-only content differences. Check normalized extracted PDF text for the exact new heading, the missing old heading and unchanged surrounding content, and render the affected page to inspect line fit and adjacent content. Preserve existing print-quality and redaction checks. Add no test files.
- Before push, check the exact full changes and PDF with the guide’s independent public-content review and gitleaks. Verify the reviewed PDF’s hash against the tracked file and release asset. After merge verify live Pages content, both current links and historical URLs; the cited v0.0.3 link must still resolve to identical bytes.
- Record the delivery check or bounded unreachable outcome, archive hash and index checks, cleanup inventory, and a short source rebuild. Do not call the work finished if an archive, redaction, or live-publication check fails.
