# QA — Symbiote Spider 1.6.47

- `npm test`: 190 aprovados, 0 falhas.
- `npm run check`: 70 JavaScript/MJS, 37 JSON, versões 1.6.47 e dependências estáveis conferidas.
- 147/147 referências de áudio verificadas; OGGs preservados byte a byte.
- Cobertura: recuperação do registro ausente; índice malformado falha de forma conservadora; mineração do núcleo cancelada; blocos comuns continuam quebráveis.
- Patch reconstruído sobre a fonte 1.6.46: 607 arquivos idênticos, sem ausências/extras/diferenças.
- ZIP CRC e SHA-256 conferidos.
- Não houve teste no Minecraft Bedrock real. Mocks não provam inventário real, reinício/chunk reload ou desempenho Android.
- O núcleo ainda usa `minecraft:geometry.full_block`/textura 16×16; malha externa pendente.
