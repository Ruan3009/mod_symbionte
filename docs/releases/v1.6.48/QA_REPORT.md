# QA — Symbiote Spider 1.6.48

- `npm test`: **198 aprovados, 0 falhas**.
- `npm run check`: **72 JS/MJS**, **37 JSONs**, versões de BP/RP e dependências estáveis conferidas.
- **147/147** referências de áudio verificadas; os OGG permanecem byte a byte idênticos à 1.6.47.
- Oito testes novos cobrem exposição acumulativa por fogo, recuperação quando a chama cessa, exclusão de lava/magma/temperatura, perturbação por sino/Warden, limite de expulsão e migração.
- Patch aplicado sobre fonte limpa 1.6.47: 607 arquivos originais, 25 adicionados/alterados, zero removidos; reconstrução produziu os mesmos 621 arquivos da fonte 1.6.48.
- BP/RP extraídos do MCADDON correspondem aos pacotes empacotados; MCADDON contém somente os dois packs.
- ZIP CRC e SHA-256 conferidos.

## Limites de runtime
Minecraft Bedrock Android 1.26.66.1 não foi executado. Mocks não provam eventos reais de fogo, Sonic Boom, interação do sino, separação visual, persistência após reinício/chunk unload ou desempenho Android. Sino por redstone/projétil não detectado. O núcleo ainda é `minecraft:geometry.full_block` com textura 16×16; malha 3D Void Meteor pendente.

## Estado
Fogo e som implementados no código e cobertos por testes automatizados. Fases 2 e 5 continuam abertas; validação in-game pendente.
