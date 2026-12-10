# Rebuild patch archive

This file contains a base64-encoded gzip archive of the UTF-8 unified patch.

To reconstruct the patch file:

1. Decode this file's contents from Base64 into `rebuild.patch.gz`.
2. Decompress it with gzip to obtain `rebuild.patch`.
3. Apply it from the root of the supplied 1.6.91 source tree with `git apply rebuild.patch` (or review the patch before applying).

Base source archive SHA-256: `29b50486ed42ec58b4ce6172de947c42761fe8f47c067a9555c92d6fa7d840f1`.
Patch SHA-256 after decompression: `f4bcce935f46fd35cb8c3e6464796eef08d0915dea0e94b11e841f9b208b790e`.

This is a development reconstruction candidate, not a verified copy of the original 1.6.93.
