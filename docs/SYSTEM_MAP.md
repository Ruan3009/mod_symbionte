# System Map

This map is a conceptual overview of the intended lifecycle. It describes how the systems should relate; it does not assert that every arrow is fully implemented in the latest source package.

```mermaid
flowchart TD
    A["Meteor / arrival event"] --> B["Impact inspection & build protection"]
    B --> C["Persistent symbiote core"]
    C --> D["Incubation, environment & nutrition"]
    D --> E["Free symbiote entity"]
    E --> F["Autonomy: explore, shelter, evade, seek food"]
    F --> G["Host evaluation"]
    G --> H["Compatibility"]
    G --> I["Willingness / resistance"]
    G --> J["Body utility"]
    H --> K["Bonding and host relationship"]
    I --> K
    J --> K
    K --> L["Host-linked Venom manifestation"]
    L --> M["Abilities, costs & biological state"]
    M --> N["Shared events and relationship memory"]
    N --> O["Dialogue, personality & voice"]
    N --> F
    K --> P["Separation / rejection"]
    P --> E
    P --> Q["Long-term evolution / life-cycle records"]
```

## Cross-cutting systems

- **Persistence and recovery:** lifecycle state, relationship history, host linkage, and pending world operations.
- **Biological state:** hunger, energy, rest, and exposure.
- **Decision priorities:** survival, protection, exploration, host preference, and relationship context.
- **Performance controls:** bounded tick work, limited scans, cooldowns, and mobile profiling.
- **Validation:** source checks, automated tests, package checks, and Bedrock in-game tests.

## Key invariants

1. Compatibility, host resistance, and body utility remain distinct.
2. The free symbiote and host-linked Venom form are different lifecycle states.
3. Dialogue must not invent memories or claim unobserved events.
4. Missing optional audio must not corrupt the dialogue or relationship state.
5. Lifecycle retries must be idempotent and must not duplicate cores or bonds.
6. New features should not silently remove previously validated behavior.
