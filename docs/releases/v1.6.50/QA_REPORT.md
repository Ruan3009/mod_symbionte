# QA — Symbiote Spider 1.6.50

- `npm test`: 218 aprovados, 0 falhas, em duas execuções sequenciais e na árvore reconstruída pelo overlay.
- `npm run check`: 72 JS/MJS, 37 JSON, manifests/dependências estáveis conferidos.
- 147/147 referências de áudio válidas; 147 OGGs comparados byte a byte com 1.6.49, sem mudanças.
- Base 1.6.49: 632 arquivos. Fonte final: 645 arquivos. Overlay: 27 caminhos adicionados/alterados, 0 removidos.
- Aplicação do overlay à fonte limpa reconstruiu exatamente 645 arquivos, sem ausências, extras ou diferenças.
- BP/RP internos do MCADDON são idênticos aos MCPACKs individuais. MCADDON contém exatamente os dois packs.
- CRC dos ZIPs e SHA-256 dos cinco artefatos conferidos.

## Limitações
Bedrock Android 1.26.66.1 não foi executado. Mocks não comprovam comportamento dos eventos de fogo/Sonic Boom, textura no motor, persistência após reinício/chunk unload, multiplayer ou desempenho. Sino via redstone/projétil não detectado. Malha 3D Void Meteor pendente.
