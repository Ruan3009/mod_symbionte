# Symbiote Spider
### A living symbiote companion concept for Minecraft Bedrock

**Symbiote Spider** is an ambitious Minecraft Bedrock addon project exploring what it would feel like to share a world with a symbiote that has its own instincts, needs, memories, personality, and relationship with its host.

The goal is not simply to add a Venom-shaped character. The project is built around a larger idea: **a companion that behaves like a living organism rather than a static entity or a command-following pet.**

> A symbiote should not feel like an item the player equips. It should feel like another mind sharing the same world.

The project is being developed for Bedrock, with Android/mobile performance and real-world gameplay constraints in mind.

---

## Why this project is different

Most creature addons focus on appearance, combat, or a collection of abilities. Symbiote Spider aims to connect several systems into one persistent experience:

- **Independent life:** a free symbiote can explore, seek shelter, react to danger, and pursue biological needs.
- **Host evaluation:** compatibility, resistance, and the practical usefulness of a host body are treated as different factors.
- **A relationship that matters:** how the player treats the symbiote should influence trust, reactions, dialogue, and future decisions.
- **Character-driven dialogue:** speech should be tied to context, emotional state, memory, and the current relationship—not random lines repeated on a timer.
- **Biological survival:** hunger, energy, rest, fire, and sonic disruption are intended to affect the symbiote's choices and behavior.
- **A complete life cycle:** the long-term direction connects impact and incubation, free-form life, host bonding, manifestation, separation, and evolution.

The ambition is to make these systems reinforce one another. A hungry symbiote should not only display a hunger message; hunger should influence its priorities. A host who repeatedly protects it should not merely increase a number; that history should eventually change how the symbiote behaves.

## Project status

This is an active, unfinished project. The design and historical implementation are substantial, but the latest complete source package is not currently available in the development workflow.

| Area | Status |
|---|---|
| Historical Bedrock implementation | Documented through version 1.6.55 in the repository's archived QA and patch records |
| Latest maintainer-reported version | 1.6.93 |
| Current development focus | Phase 4: dialogue, personality, memory, and voice |
| Latest source package | Recovery required before safe integration and release |
| Current in-game verification of 1.6.93 | Not yet confirmed |
| Public release/download metrics | Not available in this repository at this time |

The version number 1.6.93 is the latest version reported by the maintainer, **not a claim that this repository currently contains a complete 1.6.93 source tree or release package**. The available GitHub history contains project documentation and historical patch material; the newest source package must be recovered before code changes can be safely applied.

The latest detailed automated QA record in this repository is for **1.6.55**. Its results are historical and must not be interpreted as a test report for 1.6.93.

## Development direction: nine connected phases

The project roadmap is organized into nine phases. These are not nine unrelated feature lists; they describe a symbiote's progression through a world and a relationship.

1. **Arrival and impact** — a meteor event that evaluates terrain, adapts its impact, records the event, and protects nearby builds.
2. **Core and incubation** — a persistent biological core with environmental incubation, feeding, rupture, and recovery.
3. **Birth and free life** — a free symbiote entity with early autonomy, survival priorities, and host-seeking behavior.
4. **Intelligence and identity** — decision-making, personality, memory, relationship, dialogue, and voice.
5. **Biology and weaknesses** — hunger, energy, rest, fire exposure, and sonic disruption connected to survival.
6. **Host search and compatibility** — evaluating potential hosts based on distinct biological and contextual factors.
7. **Bonding and resistance** — the struggle and eventual cooperation between two wills.
8. **Manifestation and abilities** — a host-linked Venom form, partial manifestation, and abilities with meaningful costs.
9. **Long-term relationship and evolution** — persistent history, recognition, development, and a complete life cycle.

The roadmap separates implemented work, planned work, comic-book inspiration, and original addon mechanics. A proposal does not become an implemented feature merely because it appears in the design.

## Design principles

### 1. Behavior before spectacle
Visual effects and combat abilities matter, but they should express the creature's state. The symbiote should have reasons to move, wait, retreat, feed, protect, or communicate.

### 2. Persistent identity
The symbiote is an individual, not a disposable spawn. Its history, relationship, and learned familiarity should survive ordinary gameplay transitions when the engine permits it.

### 3. Systems remain distinct
Compatibility is not the same as willingness. Willingness is not the same as physical usefulness. Personality should influence decisions without silently rewriting biological compatibility.

### 4. Contextual dialogue
A line should have a reason to occur. Repetition control, cooldowns, state checks, and memory-aware selection are core quality requirements—not optional polish.

### 5. Mobile-aware engineering
Bedrock Android is a target environment. Entity counts, tick work, pathfinding, world reads/writes, persistence, and recovery must be considered carefully.

### 6. No silent regressions
Changes should preserve existing behavior unless a change is explicitly intended. Historical versions and validation records are retained as references; they are not replaced by unverified claims.

### 7. Honest validation
Automated tests, static checks, simulated environments, and in-game tests prove different things. The project documents what was actually checked and what remains uncertain.

## Current Phase 4 focus

Phase 4 is intended to make Venom feel like a recognizable individual:

- A distinct, low, rough, organic voice direction with lively delivery and emotional range.
- Different performance styles for curiosity, dry sarcasm, playful provocation, controlled threat, brief anger, protectiveness, rare sincerity, and absurd humor.
- Dialogue that responds to the host, current events, and relationship history.
- Fewer repeated lines and no dialogue loops without a meaningful state change.
- A clear separation between prepared dialogue text, generated/recorded audio, and audio confirmed to be integrated in-game.

The approved voice direction is a creative reference. New paid audio generation is not a dependency of the project; available audio and existing resources should be used responsibly.

## Repository documentation

- [Nine-phase roadmap](docs/PHASE_ROADMAP_PTBR.md)
- [Comic research and adaptation notes](docs/COMICS_ADAPTATION_ROADMAP_PTBR.md)
- [Project vision and system design](docs/PROJECT_VISION.md)
- [Technical direction and architecture](docs/TECHNICAL_DIRECTION.md)
- [System map](docs/SYSTEM_MAP.md)
- [Development and contribution notes](CONTRIBUTING.md)
- [Development status and validation policy](docs/STATUS_AND_VALIDATION.md)
- [Phase 2 — core and incubation](docs/phases/phase-2-incubation.md)
- [Phase 3 — free symbiote and hosts](docs/phases/phase-3-free-symbiote.md)
- [Phase 5 — biology and weaknesses](docs/phases/phase-5-biology.md)
- [Historical 1.6.55 changelog](docs/releases/v1.6.55/CHANGELOG.md)
- [Historical 1.6.55 QA report](docs/releases/v1.6.55/QA_REPORT.md)
- [Historical Phase 3 status](docs/releases/v1.6.55/PHASE_3_STATUS.md)

## Research and inspiration

The project draws inspiration from symbiote stories involving the black suit, Eddie Brock and Venom, host relationships, separation, descendants, and the wider Klyntar mythology. The comic research document distinguishes published material from interpretation and original game design.

This is a **fan-made, non-official project**. It is not affiliated with or endorsed by Marvel, Mojang, or Microsoft. Venom and related Marvel characters are third-party intellectual property. The repository is intended to document development and research; rights and platform rules must be considered before any commercial distribution.

## Development and testing

The project targets Minecraft Bedrock on Android/mobile. The maintainer has reported Bedrock 1.26.66.1 as a target version, but compatibility must be verified against each actual package.

A responsible validation pass should distinguish:

- source and JSON consistency;
- script tests and mocked engine behavior;
- package integrity and asset references;
- world persistence and recovery;
- collision, navigation, animation, and entity behavior in Bedrock;
- multiplayer behavior and mobile performance.

A passing script test does not prove in-game physics, pathfinding, animation, multiplayer, persistence, or frame rate.

## Current reconstruction candidate — 1.6.93

The maintainer recovered the complete **1.6.91** source archive and used it to prepare a **1.6.93 reconstruction candidate** on the [rebuild/v1.6.93-candidate branch](https://github.com/Ruan3009/mod_symbionte/tree/rebuild/v1.6.93-candidate). The branch contains the reproducible code/documentation patch, source provenance, changelog, and QA report.

- Automated regression suite: **663 passed, 0 failed**.
- Structural/package check: **PASS**.
- Voice library: all **3,666 OGG files** retained byte-for-byte from the recovered 1.6.91 archive.
- Source changes: 13 existing files modified, 8 documentation files added, 0 paths removed.
- Minecraft Bedrock in-game validation: **pending**.

The original 1.6.93 source and complete 1.6.92/1.6.93 change records were not available. This candidate must not be described as an exact copy of, or verified equivalent to, the original 1.6.93. The large installable/source archives are distributed separately; this branch stores the patch and evidence, not a duplicate of the approximately 150 MB Resource Pack.

[Open the reconstruction patch and QA documents](https://github.com/Ruan3009/mod_symbionte/tree/rebuild/v1.6.93-candidate/patches/v1.6.93-rebuild).

## Download and source availability

The maintainer has reported download/retrieval errors for versions 1.6.91–1.6.93. Until the correct source and package are recovered and checked, this repository should not be treated as a verified mirror of those versions or as a current installable release.

The project will not silently replace the latest intended base with an older version. Any fallback would need to be clearly identified and approved.

---

*Built iteratively by an independent creator, with a focus on creature behavior, persistent character identity, and systems that make the world feel alive.*
