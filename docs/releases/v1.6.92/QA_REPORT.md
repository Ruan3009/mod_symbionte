# QA Report — v1.6.92

- `npm test`: **658 passed, 0 failed**.
- `npm run check`: passed.
- Syntax validation: 130 JS/MJS files.
- JSON validation: 42 files.
- Voice catalogue: 3,674/3,674 OGGs, manifest entries, sound definitions and files matched.
- Selected-take-2 line selection: all eight clips reachable in intended contexts under deterministic seed sweep.
- Original audio preservation: 3,666 files, 151,194,547 bytes, zero SHA-256 mismatches.
- Original manifest preservation: 3,666 records, zero changed or missing entries.
- Original sound-definition preservation: 3,666 entries, zero changed or missing definitions.
- In-game Bedrock import/playback: **pending device test**.

The automated suite validates static package structure and code paths; it does not prove audibility in the Minecraft client.
