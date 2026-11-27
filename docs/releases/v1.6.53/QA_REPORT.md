# QA — Symbiote Spider 1.6.53

- `npm test`: **235 aprovados, 0 falhas**.
- `npm run check`: 72 JavaScript/MJS, 38 JSON, manifests e dependências estáveis 2.11.0/2.3.0.
- 147/147 referências de áudio válidas.
- Testes novos: reidratação do diário em nova instância simulada; chunk unload/reload; interrupção antes/depois do marcador; rollback/retry; snapshot estéril; chaves/tipos desconhecidos; progresso/estágio/temporizador contraditórios.
- Base 1.6.52: 681 arquivos; fonte 1.6.53: 688 arquivos; overlay 17 entradas (7 adicionadas, 10 modificadas, 0 removidas).
- Aplicação do overlay à cópia limpa: 688 arquivos, zero ausentes/extras/diferentes.
- Testes/checker executados de novo na cópia reconstruída: 235/235 e PASS.
- 147 OGGs byte a byte idênticos à 1.6.52.
- Packs extraídos do MCADDON batem com os MCPACKs individuais; MCADDON contém exatamente os dois packs; CRC e SHA-256 conferidos.

## Limite de validação
Testes Node usam mocks. Minecraft Bedrock Android 1.26.66.1 não foi executado. Renderização, colisão, persistência no motor, UI real, multiplayer e FPS ainda precisam de validação real. A pendência de runtime não bloqueia começar a fase 3.
