# QA — Symbiote Spider 1.6.38

## Ambiente e base
- Base imediata: fonte completa 1.6.37.
- Minecraft mínimo declarado: 1.26.60.
- APIs estáveis: `@minecraft/server` 2.11.0 e `@minecraft/server-ui` 2.3.0.
- UUIDs de cabeçalho, módulos e dependências BP/RP preservados.

## Testes automatizados
- `npm test`: **131 aprovados, 0 falhas**.
- `npm run check`: **66 arquivos JS/MJS** verificados e **33 JSONs** parseados.
- 147/147 referências de áudio conferidas.
- Novos cenários de borda: coordenadas negativas, margem de proteção em posições negativas, limites horizontais ±30.000.000, Y=-64/Y=319, separação entre dimensões, serialização/round-trip e consultas ao redor de um centro negativo.
- Os cenários verificam que marcas válidas não desaparecem por erro de arredondamento e que marcas de uma dimensão não contaminam outra.

## Preservação de recursos
- Resource Pack: **331 arquivos** no total.
- Os **330 arquivos além do manifesto principal** são byte a byte idênticos à 1.6.37; somente o manifesto principal foi atualizado.
- **147 OGGs** decodificados por FFmpeg sem erro.
- **144 PNGs** passaram na validação de integridade.
- Nenhum modelo, geometria, textura, animação, controlador, item, habilidade, diálogo ou áudio foi alterado.

## Replay e empacotamento
- Patch 1.6.37 → 1.6.38 aplicado sobre fonte limpa: **497 arquivos**, zero ausências, zero extras e zero diferenças.
- `npm test` e `npm run check` passaram na cópia reconstruída.
- ZIP-fonte extraído: **498 arquivos**, todos idênticos à árvore de desenvolvimento.
- Os testes e checks também passaram dentro do ZIP-fonte extraído.
- Behavior Pack, Resource Pack, MCADDON e ZIP-fonte reabertos, CRC e SHA-256 verificados; manifestos internos conferidos em 1.6.38.

## Não comprovado em runtime
- Não foi iniciado Minecraft Bedrock Android 1.26.66.1 nesta sessão.
- Permanecem sem confirmação in-game: inicialização real da Script API 2.11.0, Dimension.getBiome, eventos de colocação/quebra, dynamic properties, renderização de partículas/sons, comportamento com chunks descarregados e desempenho móvel.
- Os mocks/testes automatizados não substituem o teste no motor Minecraft.

## Situação
- Validação automatizada/estrutural: aprovada.
- Runtime Bedrock Android: pendente porque o aparelho do usuário está temporariamente indisponível.
- Fase 1 — meteoros e impacto: em andamento.
- Fase 2 — incubação persistente do núcleo: não iniciada.
