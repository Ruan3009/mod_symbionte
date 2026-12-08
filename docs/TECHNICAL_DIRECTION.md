# Technical Direction

This document describes the intended system boundaries and engineering direction. It is not a substitute for inspecting the current source package. Where a subsystem is not confirmed in the latest recovered source, it is labeled as a design target rather than an implementation claim.

## System overview

The addon is organized conceptually around a lifecycle and a set of shared biological/relationship records:

`Impact → Core → Free Symbiote → Host Evaluation → Bond → Manifestation → Separation / Evolution`

The lifecycle should be recoverable. A reload, chunk unload, interrupted operation, or failed world write should not create duplicate cores, lose the host link, or leave the symbiote in contradictory states.

## Responsibility boundaries

### Lifecycle and world interaction
Responsible for impact placement, terrain inspection, construction protection, persistent event records, and recovery. World mutation should be bounded and resumable rather than performed as a large synchronous burst.

### Biological state
Owns hunger, energy, rest, exposure, and survival-related thresholds. These values should have one authoritative source of truth. UI, dialogue, and behavior should read state rather than maintain conflicting copies.

### Free-form autonomy
Chooses among survival and exploration goals such as moving, sheltering, avoiding threats, seeking food, and evaluating hosts. The decision loop should use bounded work, clear priorities, and cooldowns to prevent oscillation.

### Host evaluation and bonding
Keep compatibility, willingness/resistance, and body utility separate:
- **Compatibility:** biological suitability.
- **Willingness/resistance:** how strongly the host contests the bond.
- **Body utility:** mobility, strength, durability, senses, and useful capabilities.

Personality can change preferences and tactics, but should not silently change the biological compatibility score.

### Personality, memory, and relationship
Memory should store observed events and their meaning, not invented narrative facts. Relationship updates should be explicit, bounded, and persistent. Dialogue should query these systems instead of maintaining a separate fictional history.

### Manifestation and abilities
The humanoid Venom presentation is a host-linked form. Ability costs, cooldowns, and energy should be coordinated with biological state. Visual manifestation must not become a separate, contradictory identity record.

### Dialogue and voice
Dialogue selection should consider:
- current state and event;
- host identity and relationship;
- recent lines and repetition cooldowns;
- priority (critical warning vs. ambient remark);
- available audio asset and confirmed integration status.

Text content, voice direction, audio files, and in-game playback are separate deliverables and should be tracked separately.

## Reliability patterns

- **Idempotency:** retrying a lifecycle action should not duplicate its result.
- **Persistence:** store only necessary state and validate it when loading.
- **Recovery:** interrupted operations should have a clear pending state and retry path.
- **Bounded processing:** cap per-tick work and avoid unbounded scans.
- **Defensive validation:** reject malformed or contradictory saved state.
- **Graceful degradation:** missing optional audio should not break dialogue logic.
- **Compatibility discipline:** do not remove older behavior silently when adding a new subsystem.

## Performance considerations for Bedrock mobile

The target environment has limited CPU and memory compared with desktop Java modding. Engineering priorities include:

- avoid scanning large world areas every tick;
- use event-driven updates where possible;
- cache safe, short-lived observations rather than repeatedly querying the same world data;
- limit active autonomous entities and expensive navigation updates;
- stagger persistence and recovery work;
- avoid synchronous large terrain edits;
- profile actual Android gameplay rather than relying only on desktop mocks.

These are engineering requirements and review criteria. They do not imply that performance profiling has already been completed for the latest version.

## Dialogue quality safeguards

Dialogue should be state-driven and anti-repetitive. A line should have:
1. a trigger or eligible state;
2. a priority;
3. a cooldown or recent-use guard;
4. a valid speaker/host context;
5. an audio mapping, if audio is available.

High-priority events may bypass ambient cooldowns, but should still have deduplication. The system should avoid two lines that contradict one another in the same moment.

## Validation layers

A full release validation should include:
1. static syntax and data checks;
2. unit tests for pure logic;
3. integration tests with engine mocks;
4. package and asset-reference checks;
5. in-game Bedrock tests;
6. mobile performance and long-session checks;
7. regression checks against previously validated behavior.

The validation report must identify the exact version and source/package tested.
