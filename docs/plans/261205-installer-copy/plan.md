# Plan: Correct the Dryforge documentation heading

## T1 — Revise the source and stage verified publication files (R1, R2)

Work targets: the verified guide manuscript source set (the opening section heading in `compose/intro.md`), `build_v4.py` and `print_v4.js` version marks or names, and the repository's `index.html`, `agent-pc-guide-v0.0.4.pdf`, and `README.md`. Work from an isolated copy of the current manuscript; prove it corresponds to GitHub main before changing it. The Korean heading is target-language product copy, not English process prose. Produce one corrected HTML/PDF pair from the same build. Stage only the listed public files. Keep the original v0.0.3 PDF untouched. The one writer owns both the source and generated targets, so there is no parallel overlap or separate wiring.

Gate: successful build/print, scoped HTML comparison, normalized PDF text comparison, visual inspection of the changed page, and a recorded SHA-256. Content and layout evidence belong in private scratch. A mismatch means stop and diagnose, not publish. The version strings have to change in the source before generation because the outputs read them.

## Reviewed integration, delivery, and finish (R2, R3)

- Copy the archived 3-doc as sanitized English files into `docs/plans/261205-installer-copy/`. Apply the existing public repository and independent exact-diff/exact-PDF gates and then submit the reviewed PR, because its merge SHA is the release tag target. Publish the approved artifact as the v0.0.4 release without modifying older tags/assets. Verify the published content, link/hash compatibility, and the unchanged v0.0.3 blob.
- Prepare the NAS write and owner-laptop route checks in parallel with publication if their inputs are ready, but only deliver the exact verified artifact. Follow the existing project archive guard, lock, index and quiet windows. Record archive verification, result of the bounded laptop delivery check, and restore/rebuild instructions. Only update the current private source after ownership/provenance is established and avoid overwriting unrelated work. Clean up eligible trial/output copies only after hash read-back, and prove re-run from the retained set. Report links, SHA, and completion in the task thread.

## Execution Graph

```yaml
tasks:
  - id: T1
    depends: []
    risk: NONE
regen_barriers: []
```
