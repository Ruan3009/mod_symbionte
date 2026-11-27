# QA — Symbiote Spider 1.6.55

## Resultados
- `npm test`: **265 aprovados, 0 falhas**.
- A bateria completa passou em três execuções consecutivas após a última correção do cenário determinístico de replay.
- `npm run check`: **76 JavaScript/MJS** sintaticamente válidos; **38 JSONs** parseados; manifests BP/RP, UUIDs/dependências e APIs estáveis 2.11.0/2.3.0 conferidos; **147/147** referências de áudio válidas.

## Cobertura
- Compatibilidade não se altera quando a vontade do hospedeiro é modificada.
- Utilidade corporal afeta preferência separadamente de compatibilidade e vontade.
- Animais passivos, villagers, monstros comuns, iron golem, Warden e bosses têm perfis/resistências distintos.
- Controle de player continua separado; Ender Dragon/Wither bloqueados em pontos de registro/vínculo.
- Personalidades estratégica/manipuladora, predatória, protetora/leal e impulsiva/egoísta alteram prioridades e limiares.
- Caça terrestre/aquática, corpos móveis, presas permitidas/excluídas, procura de área, sucesso de morte confirmada e familiaridade corporal.
- Parasitismo: dano recusado não dá alimento/energia; sucesso confirmado credita apenas o dano real; acumulador preservado para retry.
- Corpos não orgânicos não podem ser consumidos.

## Reconstrução limpa
- Fonte base 1.6.54: 698 arquivos.
- Fonte final 1.6.55: 707 arquivos.
- Overlay: 22 entradas; 9 adicionadas, 13 modificadas, zero removidas.
- Aplicação a cópia limpa: 707 arquivos, zero ausentes, extras ou diferenças.
- Testes repetidos na cópia reconstruída: 265/265; checker PASS.
- 147 OGGs idênticos byte a byte à 1.6.54.
- BP/RP e MCADDON verificados; MCADDON contém exatamente os dois packs.
- CRC de ZIPs e SHA-256 dos cinco artefatos conferidos.

## Limites de runtime
Minecraft Bedrock Android 1.26.66.1 não foi executado. Testes Node/mocks não comprovam física, pathfinding, animação de ataque, comportamento de cada mob, persistência do engine, multiplayer ou FPS. A API não permite copiar as memórias internas privadas da IA vanilla; familiaridade é estado próprio do addon.
