# Relatório de QA — Symbiote Spider 1.6.44

## Resultado automatizado
- `npm test`: **175 aprovados, 0 falhas**.
- `npm run check`: **70 arquivos JS/MJS** com sintaxe válida; **37 JSONs** analisados.
- Áudio: **147/147** referências e caminhos conferidos.
- Manifestos BP/RP: versão 1.6.44, dependências recíprocas e UUIDs preservados.
- APIs estáveis declaradas: `@minecraft/server` 2.11.0 e `@minecraft/server-ui` 2.3.0; motor mínimo 1.26.60.

## Novos testes
1. Núcleo é criado como bloco com dados persistentes individuais, e não como entidade estacionária para novos impactos.
2. Dados por bloco ficam abaixo do limite de 1 KB; payload que excede o limite é rejeitado e não entra no índice.
3. Ticks nativos avançam o progresso em passos de 20 ticks e atualizam o estado visual.
4. Interação direta do jogador chama a investigação, informa perfil/estado/estágio e não altera o progresso.
5. Cooldown de dois segundos limita repetição por jogador/núcleo.
6. Componentes onPlayerInteract e onTick são registrados no StartupEvent.
7. Índice persistente contabiliza blocos carregados e descarregados sem varrer todo o mundo.
8. Callback de liberação cria a gosma livre com dados/identidade previstos; falha de inicialização ou de confirmação não cria duplicatas.
9. As cinco texturas do atlas (sealed, awakening, active, ready, uncertain) existem e são PNG 16x16 válidos.
10. Definição do bloco inclui estados, block entity, tick nativo e imobilidade por pistões.

## Estrutura e preservação
- 70 JS/MJS e 37 JSONs verificados.
- 147 OGGs e caminhos de áudio continuam válidos.
- UUIDs de cabeçalho, módulos e dependências mantidos.
- Resource Pack 1.6.43: 332 arquivos; 1.6.44: 338 arquivos. Nenhum arquivo anterior foi removido. Arquivos adicionados: cinco PNGs de estágio e o atlas de terreno. Arquivos modificados: manifest.json, texts/en_US.lang e texts/pt_BR.lang. Os demais recursos visuais/sonoros permanecem idênticos.
- Fonte 1.6.43 → 1.6.44: 559 arquivos de base, 16 adicionados e 14 modificados. O overlay foi aplicado numa cópia limpa, reconstruindo 575 arquivos com zero ausências/extras/diferenças. npm test e npm run check também passaram na cópia reconstruída.

## Limitações de runtime
- Minecraft Bedrock Android 1.26.66.1 não foi executado nesta sessão.
- Node/mocks não provam que o jogador recebe a interação real no PC/celular, que o callback nativo de tick roda conforme esperado, nem persistência após chunk/world reload.
- Aparência, colisão, feedback visual, áudio e desempenho precisam de execução no motor Bedrock.

## Estado
- Fase 1: implementação concluída; validação in-game pendente externamente e não bloqueadora do desenvolvimento.
- Fase 2: em andamento; bloco-núcleo persistente e interação direta por jogador implementados no código e testados por mocks.
