# Symbiote Spider 1.6.93 — reconstruction changelog

## Phase 4G: more reliable memory recall

- Expanded Portuguese concept and category normalization for promises, preferences, goals, boundaries, relationship repair, and support requests.
- Kept `goal` and `preference` distinct so questions about objectives do not get routed to preference memories.
- Specific category and topic matches now outrank the recency of an unrelated note.
- Specific questions with no relevant match no longer receive an unrelated recent memory as a fallback.
- Broad recall prompts can still select an eligible recent note, but the result is explicitly marked as a fallback.
- The persisted memory schema and host-scoped memory boundaries remain unchanged.

## Preserved content

- All 3,666 OGG files, sound IDs, text entries, sound definitions, and paths remain byte-identical to the recovered 1.6.91 source archive.
- Existing entities, items, models, textures, animations, controllers, gameplay systems, UUIDs, and stable Script API dependencies were retained.
- No source paths were removed.

## Provenance

This candidate was reconstructed from the supplied `SymbioteSpider_Source_v1.6.91_Phase4FMemoryRelevance.zip`. The original 1.6.93 source package and complete 1.6.92/1.6.93 change records were not available for comparison. This is therefore a documented reconstruction candidate, not a claim of exact equivalence with the original 1.6.93.
