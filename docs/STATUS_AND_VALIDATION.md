# Development Status and Validation Policy

## Snapshot

- Latest version reported by the maintainer: **1.6.93**.
- Historical detailed QA available in this repository: **1.6.55**.
- Current focus reported by the maintainer: **Phase 4 — dialogue, personality, memory, and voice**.
- Latest complete source archive recovered in this workflow: **1.6.91** (SHA-256 recorded in the reconstruction branch).
- 1.6.93 reconstruction candidate: **built from 1.6.91; original 1.6.93 equivalence not verified**.
- In-game validation of the candidate: **not yet performed**.

This status is intentionally conservative. It distinguishes the maintainer's latest version information from what can be inspected and reproduced from this repository.

## What the repository currently demonstrates

The repository contains the project roadmap, architecture and research documentation, historical 1.6.55 records, and a reproducible 1.6.93 reconstruction patch. The complete 1.6.91 source archive was recovered from the maintainer and used as the base for the candidate.

The candidate reports 663 automated tests passing, a successful structural check, and byte-identical preservation of all 3,666 OGG files. It is not a verified complete mirror of the original 1.6.93 because that original source and its intervening change records were not available.

## Historical QA: 1.6.55

The existing 1.6.55 QA record reports:
- 265 automated tests passing, with zero failures across three consecutive runs;
- 76 JS/MJS checks, 38 JSON checks, and 147/147 audio references;
- a clean overlay reconstruction with 707 matching files;
- 147 OGG files preserved byte-for-byte;
- zero removed paths in the documented patch.

These are historical results for the documented 1.6.55 source and process. They are not evidence that 1.6.93 passes the same tests.

## Current blockers

1. Recover the original 1.6.93 source archive and complete 1.6.92/1.6.93 change records, if available, to compare against this reconstruction.
2. Test the candidate in Minecraft Bedrock Android, including dialogue/memory behavior, audio playback, persistence, and mobile performance.
3. Reconcile any observed differences without removing existing systems or assets.
4. Keep automated, package, and in-game evidence separate in the next QA report.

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
