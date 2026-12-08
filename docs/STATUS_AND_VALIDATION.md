# Development Status and Validation Policy

## Snapshot

- Latest version reported by the maintainer: **1.6.93**.
- Historical detailed QA available in this repository: **1.6.55**.
- Current focus reported by the maintainer: **Phase 4 — dialogue, personality, memory, and voice**.
- Latest source package: **not currently recovered in the development workflow**.
- In-game validation of 1.6.93: **not confirmed**.

This status is intentionally conservative. It distinguishes the maintainer's latest version information from what can be inspected and reproduced from this repository.

## What the repository currently demonstrates

The repository contains a structured nine-phase roadmap, comic adaptation research, historical release documentation, and patch material through the historical 1.6.55 QA baseline. The documentation records previous implementation and test work in detail.

It does not currently provide a verified, complete source snapshot of 1.6.93. The missing source prevents safe code-level integration and prevents the historical QA results from being applied to the newer version.

## Historical QA: 1.6.55

The existing 1.6.55 QA record reports:
- 265 automated tests passing, with zero failures across three consecutive runs;
- 76 JS/MJS checks, 38 JSON checks, and 147/147 audio references;
- a clean overlay reconstruction with 707 matching files;
- 147 OGG files preserved byte-for-byte;
- zero removed paths in the documented patch.

These are historical results for the documented 1.6.55 source and process. They are not evidence that 1.6.93 passes the same tests.

## Current blockers

1. Recover the exact source package for the intended current base (1.6.93).
2. Verify its version metadata and file inventory.
3. Reconcile the source against the repository's historical patch/documentation record.
4. Integrate Phase 4 dialogue and voice work without deleting or regressing later features.
5. Run static checks and automated tests against that exact source.
6. Test in Minecraft Bedrock Android and record observed results separately from simulations.

## Validation language

Use these terms consistently:

- **Designed:** documented as an intended behavior.
- **Implemented:** present in the inspected source.
- **Automated-tested:** passed a named automated test on a named source version.
- **Package-checked:** archive structure and references were checked.
- **In-game-tested:** observed in Minecraft Bedrock, with version and scenario recorded.
- **Verified release:** source, package, and required test layers correspond to the same version.

Do not use “working,” “fully tested,” “optimized,” or “compatible” without specifying what was actually checked.

## Regression policy

A change should preserve existing features by default. Before modifying a system:
- identify its dependencies and persistent data;
- inspect the latest known source, not an older fallback;
- keep the patch focused;
- run relevant tests and broader regression checks;
- compare added, modified, and removed paths;
- explain intentional behavior changes;
- retain a rollback path.

No feature should be removed merely to make a new feature easier to implement without maintainer approval.

## Test report template

For each release or milestone, record:

- Version and source archive identifier/hash
- Minecraft Bedrock version and device/environment
- Static checks and exact results
- Automated test command and exact results
- Package integrity and asset-reference results
- In-game scenarios completed
- Known issues and untested areas
- Files added, modified, and removed
- Whether the package is installable and distributable
