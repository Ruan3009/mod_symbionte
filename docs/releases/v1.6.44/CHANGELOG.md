# Symbiote Spider 1.6.44 — Interactable Meteor Core Block

Continuação da fase 2. A interação com o núcleo agora é feita diretamente no bloco do mundo, e novos impactos deixam de criar uma entidade-núcleo parada.

## Núcleo como bloco real
- Novos impactos criam `ss:meteor_core_block`, com propriedades próprias por bloco via `minecraft:block_entity`.
- O núcleo mantém ID, perfil, estado biológico previsto, ambiente, progresso, duração, erro e estado de liberação.
- O estágio visual é uma block state: selado, despertando, ativo, pronto, liberado ou incerto.
- O componente `minecraft:tick` chama a lógica de incubação a cada 20 ticks. O bloco progride somente enquanto o motor processa a região carregada.
- O bloco não pode ser movido por pistões, evitando que suas coordenadas deixem de corresponder ao índice persistente.
- O inicializador verifica o conteúdo das propriedades por leitura e rejeita o bloco se exceder 1 KB de armazenamento dinâmico.

## Investigação pelo jogador
- O componente de bloco recebe `onPlayerInteract`.
- No PC, o jogador usa o botão direito do mouse no núcleo; no celular, toca no bloco.
- A análise mostra espécie prevista, estado biológico, estágio de incubação, porcentagem e ambiente de origem.
- A interação não acelera a incubação, não consome itens e tem cooldown de dois segundos por jogador/núcleo.
- `/scriptevent ss:investigate` e o botão administrativo continuam como diagnóstico geral/compatibilidade, não como caminho normal de interação.

## Transformação em gosma
- O bloco passa por `sealed`, `awakening`, `active` e `ready`.
- Ao amadurecer, registra a intenção de liberação e cria a entidade livre `ss:symbiote` com a identidade/espécie/estado previstos.
- Tag de liberação exclusiva previne duplicação após falha no checkpoint.
- Só depois de a gosma ser confirmada o bloco desaparece e sai do índice. Se não for possível confirmar, o núcleo fica `uncertain` e não tenta criar outra entidade às cegas.
- Entidades `ss:meteor_core` da 1.6.43 e diários antigos de payload `symbiote` permanecem compatíveis.

## Integridade e testes
- `npm test`: **175 aprovados, 0 falhas**.
- `npm run check`: **70 JS/MJS**, **37 JSONs**, manifests/dependências e **147/147** caminhos de áudio verificados.
- Testes adicionados para callbacks de interação e tick, análise sem avanço, cooldown, limite de 1 KB, núcleo salvo por bloco, contagem de núcleos descarregados e liberação segura.
- Atlas do Resource Pack e as cinco texturas de estágio são verificados pelo checker.

## Preservação e limitações
- UUIDs e dependências BP/RP preservados; APIs estáveis server 2.11.0 e server-ui 2.3.0.
- Resource Pack 1.6.43 tinha 332 arquivos; 1.6.44 tem 338. Nenhum arquivo foi removido. Foram acrescentados cinco PNGs de estágio e o atlas; manifesto e traduções pt-BR/en-US foram atualizados. Os demais recursos permanecem byte a byte idênticos.
- Fonte 1.6.43 → 1.6.44: 559 arquivos de base, 16 adicionados e 14 modificados; overlay reconstruído sem diferenças.
- Não houve execução dentro do Minecraft Bedrock Android 1.26.66.1. Os testes automatizados são simulações; interação real, comportamento nativo de ticks, renderização, chunk unload/reload e desempenho continuam sem validação in-game.

## Estado
Fase 2 em andamento. A investigação por clique/toque está implementada no código e coberta por mocks, mas ainda não foi observada no motor Bedrock real.
