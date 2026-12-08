# Project Vision — Symbiote Spider

## One-sentence vision

Create a Minecraft Bedrock experience in which a symbiote feels like a living, persistent character with its own needs and decisions, whose relationship with a host develops through shared events rather than through a simple equipment or pet system.

## The central experience

The player encounters an extraterrestrial organism. It is not immediately a fully obedient companion. It has a biological condition, a temperament, preferences, and a capacity to react to the world. The player can influence the relationship, but should not reduce the symbiote to a passive tool.

Over time, the experience should connect five layers:

1. **Body:** hunger, energy, rest, exposure, movement, and physical condition.
2. **Agency:** exploration, threat response, shelter, food, host evaluation, and decision priorities.
3. **Identity:** individual temperament, memory, preferences, and recognizable behavior.
4. **Bond:** trust, resistance, cooperation, rejection, and shared history.
5. **Expression:** dialogue, voice, animation, posture, and manifestation.

The design becomes compelling when a single event can affect multiple layers. For example, protecting the free symbiote during a dangerous encounter could influence its relationship memory, its later willingness to approach, and the tone it uses with the player—provided those connections are implemented and validated.

## What the project is trying to avoid

- A Venom model that only follows the player without independent behavior.
- A random dialogue box that repeats the same lines regardless of context.
- A collection of abilities disconnected from hunger, energy, or relationship.
- A host system where every mob behaves identically.
- A personality label that changes text but never changes decisions.
- A memory system that claims to remember events it did not actually record.
- A design document that presents planned features as completed code.

## Character identity

Venom is the individual character name used by this project. “Symbiote” refers to the organism/species concept, not an alternate personal name for Venom.

The character should be expressive without becoming omniscient. It may infer, react, and remember only what the addon can observe or persist. It should not claim access to private vanilla AI thoughts or hidden world information.

## Relationship model

The intended relationship is dynamic and history-based. Relevant experiences include:

- being fed or neglected;
- being protected or exposed to danger;
- being attacked, threatened, or rejected;
- receiving help during recovery;
- being treated as a partner versus an expendable tool.

These experiences should produce readable, proportionate changes. A single action should not instantly rewrite the entire relationship. Long-term behavior should emerge from accumulated evidence and decay/forgetting rules where appropriate.

## Personality model

Personality is intended to influence priorities and expression—not merely choose a random voice line. Examples of dimensions that may be represented:

- cautious ↔ impulsive;
- protective ↔ self-serving;
- curious ↔ territorial;
- strategic ↔ instinctive;
- expressive ↔ reserved.

These are design dimensions, not a claim that every dimension is currently implemented. The current code and version-specific status must be checked before describing the exact model as shipped.

## Original mechanics versus source inspiration

The project uses Marvel symbiote stories as inspiration for themes such as identity, host bonding, separation, descendants, and weaknesses. The meteor arrival, incubation timing, Bedrock-specific host logic, persistence rules, and gameplay balance are original addon adaptations.

The design aims to capture broad themes without copying comic dialogue, pages, or scripts.
