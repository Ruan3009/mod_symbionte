# Artefatos — Symbiote Spider 1.6.36

## Artefatos produzidos e validados

| Arquivo | Bytes | SHA-256 |
|---|---:|---|
| `SymbioteSpider_BP_1.6.36.mcpack` | 266717 | `938d99ea975e5938c080c32e37a6d14f971925b6e8c164f7df4d3ab2e74fb4a2` |
| `SymbioteSpider_RP_1.6.36.mcpack` | 10234038 | `a66f6768edca2c10c3bb7be1c855c48a661ee3390fd194d34ea698e152c8a086` |
| `SymbioteSpider_v1.6.36_BuildProtectionCapacityLock.mcaddon` | 10448742 | `d335e4eb09ec4c0bc2d5f3733f790ee7c8bccb78e18fcdc8d69f80ca5a8b4578` |
| `SymbioteSpider_Source_v1.6.36_BuildProtectionCapacityLock.zip` | 10582157 | `4e09143f0b2760f6282bb5d07c6e7fd2459cf50fe1044416b5b706cbcb477294` |

O patch 1.6.35 → 1.6.36 é distribuído à parte:
- Patch sem compressão: 81.195 bytes; SHA-256 `ff2138d1501e1f88fc1ec54c9e0e19aa08c108829bb0fc66b0013718d3d313bd`.
- Patch gzip Base64: 24.588 caracteres; SHA-256 gzip `b1fdfd4dfcdc9b4b79bb6d59ee19038b8e93dc452c7765a9e2469b5be47d564e`.

## Conteúdo preservado
- Resource Pack: 331 arquivos no total. Os 330 arquivos além do manifesto principal são idênticos, byte a byte, à 1.6.35; só o manifesto principal mudou.
- 147 arquivos OGG decodificados sem erro e 144 PNGs validados.
- Behavior Pack / Resource Pack: manifestos 1.6.36, UUIDs e dependências conferidos.

## Testes e reconstrução
- `npm test`: 125 aprovados, 0 falhas.
- `npm run check`: 66 JS/MJS, 33 JSONs.
- Patch aplicado em cópia limpa: 479 arquivos comparados, zero ausências, zero extras, zero diferenças. Testes e checks passaram na cópia.
- Os artefatos binários foram reabertos e verificados com `sha256sum -c`.

## Limitação
O repositório GitHub armazena esta documentação e os arquivos de controle, mas ainda não contém o ZIP-fonte/MCADDON binário completo como release asset. Mantenha o ZIP-fonte e o instalador distribuídos separadamente.
