# QA — Symbiote Spider 1.6.54

- `npm test`: **246 aprovados, 0 falhas**.
- `npm run check`: **74 JavaScript/MJS**, **38 JSONs**, manifests BP/RP e dependências estáveis 2.11.0/2.3.0; 147/147 referências de áudio.
- Testes da fase 3 cobrem prioridade sônica, abrigo por fogo/exposição, busca de alimento, repouso por energia crítica, forrageio, direção determinística, score para afastar de perigo, steering limitado, coordenadas inválidas, cooldown e evasão de criaturas hostis.
- Fonte base 1.6.53: 688 arquivos; final 1.6.54: 698 arquivos; overlay: 17 caminhos (10 adicionados, 7 modificados, 0 removidos).
- Patch aplicado a cópia limpa: 698 arquivos, zero ausentes, extras ou diferenças.
- Testes/checker repetidos na cópia reconstruída: 246/246 e PASS.
- 147 OGGs idênticos byte a byte à 1.6.53.
- BP/RP e MCADDON conferidos; CRC e SHA-256 dos cinco pacotes passaram.

## Limite
Minecraft Bedrock Android 1.26.66.1 não foi executado. Node/mocks não comprovam física, colisão, pathfinding, renderização, persistência real, UI, multiplayer ou FPS.
