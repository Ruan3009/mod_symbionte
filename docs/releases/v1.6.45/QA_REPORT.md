# Relatório de QA — Symbiote Spider 1.6.45

## Resultado automatizado
- `npm test`: **180 aprovados, 0 falhas**.
- `npm run check`: **70 arquivos JS/MJS** com sintaxe válida; **37 JSONs** analisados.
- Áudio: **147/147** referências/caminhos conferidos; OGGs idênticos ao baseline 1.6.44.
- Manifestos BP/RP: versão 1.6.45, UUIDs/dependências recíprocas preservados.
- APIs estáveis declaradas: `@minecraft/server` 2.11.0 e `@minecraft/server-ui` 2.3.0; motor mínimo 1.26.60.

## Novos testes e cobertura
1. Classificação de biomas, incluindo separação entre manguezal e biomas frios.
2. Amostragem do bioma atual e dos seis blocos adjacentes para água e fontes de calor.
3. Cálculo do fator combinado e limite de taxa entre 0,35 e 1,5.
4. Persistência de bioma, água, calor, luminosidade e ritmo efetivo no bloco-núcleo.
5. Luminosidade é observada e apresentada, mas não altera a incubação.
6. Transição de `ready` para `rupturing`, temporizador persistente e liberação somente após a sequência de ruptura.
7. Falha de confirmação na etapa de nascimento mantém o estado `uncertain` e não deixa uma gosma válida/duplicada.
8. Definição/atlas e seis texturas de estágio são verificadas; emissão máxima é limitada a 7.
9. Os testes anteriores de bloco persistente, interação direta, cooldown, índice, limite de 1 KB, migração e compatibilidade continuam ativos.

## Preservação e integridade
- Resource Pack 1.6.44: 338 arquivos; 1.6.45: 339 arquivos. Nenhum arquivo anterior foi removido.
- Arquivo RP adicionado: `textures/blocks/meteor_core_rupturing.png`.
- Arquivos RP modificados: `manifest.json`, `texts/en_US.lang`, `texts/pt_BR.lang`, `textures/terrain_texture.json`.
- Os 147 arquivos OGG foram preservados byte a byte.
- Fonte 1.6.44: 575 arquivos; fonte 1.6.45: 585 arquivos (10 adicionados e 16 modificados; zero removidos).
- O overlay foi aplicado sobre uma cópia limpa da fonte 1.6.44 e reconstruiu os 585 arquivos com zero ausências, extras ou diferenças. `npm test` e `npm run check` também passaram na cópia reconstruída.

## Limitações de runtime
Minecraft Bedrock Android 1.26.66.1 não foi executado nesta sessão. Os testes Node usam mocks e não provam persistência real, renderização, áudio, ticks nativos, multiplayer ou desempenho Android. O núcleo ainda usa `minecraft:geometry.full_block` e textura 16×16; a malha 3D externa não está integrada. Luz é registrada, não usada como modificador de incubação; fontes de calor são blocos adjacentes reconhecidos, não uma simulação térmica completa.

## Estado
Fase 1: implementação concluída; validação in-game pendente externamente. Fase 2: em andamento; leitura ambiental, fissuras por estágio e sequência de ruptura estão implementadas no código e cobertas por testes Node/mocks.
