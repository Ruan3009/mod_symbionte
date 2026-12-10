# QA report — Symbiote Spider 1.6.93 reconstruction candidate

## Source

- Supplied archive: `SymbioteSpider_Source_v1.6.91_Phase4FMemoryRelevance.zip`
- SHA-256: `29b50486ed42ec58b4ce6172de947c42761fe8f47c067a9555c92d6fa7d840f1`
- The original 1.6.93 source and complete 1.6.92/1.6.93 changelogs were not available. This is a reconstruction candidate, not a verified replica.

## Automated checks

- `npm test`: **663 passed, 0 failed**.
- `npm run check`: **PASS**.
- 130 JavaScript/MJS files syntax-checked.
- 42 JSON files parsed.
- BP/RP manifests, UUID dependency references, and 1.6.93 version fields aligned.
- Stable dependencies retained: `@minecraft/server` 2.11.0 and `@minecraft/server-ui` 2.3.0.
- 3,666/3,666 physical OGGs, sound definitions, and manifest paths accounted for.
- SHA-256 byte comparison against the supplied source: **3,666 identical, 0 changed**.
- FFmpeg processed a concatenated stream through all 3,666 OGG files with exit code 0. The concat container emitted non-monotonic timestamp warnings at boundaries between independent clips; no decode errors were reported.

## Change scope

- 13 existing files modified; 8 documentation/report files added; **0 paths removed**.
- Focused code change: conversation memory relevance and category selection, with seven regression tests.
- Diagnostic labels, pack version metadata, and documentation updated to describe the candidate accurately.
- No OGG, model, texture, animation, controller, item, entity, or gameplay feature was intentionally removed or changed.

## Not tested in Minecraft

No in-game Bedrock test was performed in this session. Audible playback, world persistence after restart, real navigation/collision, multiplayer, and Android performance remain unverified. Automated tests, mocks, archive checks, and local decoding do not replace gameplay testing.
