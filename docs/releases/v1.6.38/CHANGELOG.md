# Symbiote Spider 1.6.38 — Coordinate Boundary Verification

## Escopo
- Continuação direta da 1.6.37.
- A mudança desta versão amplia a cobertura automatizada das coordenadas e dos limites do mundo; não altera a lógica de gameplay dos meteoros.
- Minecraft mínimo 1.26.60; APIs estáveis `@minecraft/server` 2.11.0 e `@minecraft/server-ui` 2.3.0.
- Manifestos BP/RP e package.json atualizados para 1.6.38; UUIDs preservados.

## Novos testes de borda
- Coordenadas negativas e arredondamento por `Math.floor`.
- Limites horizontais do mundo em +30.000.000 e -30.000.000.
- Coordenadas verticais baixas e altas (Y=-64 e Y=319).
- Isolamento das proteções por dimensão: Overworld, Nether e End.
- Margens de proteção avaliadas em centros com coordenadas negativas.
- Round-trip de serialização/deserialização com posições negativas e positivas.
- Consultas nos limites não podem deixar escapar uma coluna marcada, nem misturar marcas de dimensões diferentes.

## Resultado
- `npm test`: 131 testes aprovados, 0 falhas.
- `npm run check`: 66 JavaScript/MJS, 33 JSONs e referências de áudio verificadas.
- API estável 2.11.0 / server-ui 2.3.0; min_engine_version 1.26.60.

## Preservação
- Resource Pack: 331 arquivos no total. Os 330 arquivos além do manifesto principal são idênticos à 1.6.37.
- 147 OGGs decodificados sem erro; 144 PNGs validados.
- Nenhum modelo, geometria, textura, animação, controlador, item, habilidade, diálogo ou áudio foi alterado.

## Reconstrução
- Patch 1.6.37 → 1.6.38 aplicado em cópia limpa: 497 arquivos comparados, zero ausências, extras ou diferenças.
- ZIP-fonte final extraído e comparado: 498 arquivos, zero diferenças em relação à árvore de desenvolvimento.
- Testes e checks também passaram na cópia reconstruída e no ZIP-fonte extraído.
- BP, RP, MCADDON e ZIP-fonte passaram em CRC e SHA-256.

## Limitação
Os testes são automatizados em Node.js e mocks; não executam o motor real do Minecraft Bedrock Android 1.26.66.1. A fase 1 continua em andamento, aguardando validação in-game quando o aparelho estiver disponível.
