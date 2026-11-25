# Relatório de QA — Symbiote Spider 1.6.40

## Resultado automatizado
- `npm test`: **138 aprovados, 0 falhas**.
- `npm run check`: **66 arquivos JS/MJS** com sintaxe válida; **33 JSONs** parseados.
- Áudio: **147/147** referências/caminhos conferidos.
- Manifestos BP/RP: versão 1.6.40, dependências recíprocas e UUIDs preservados.
- APIs estáveis: `@minecraft/server` 2.11.0 e `@minecraft/server-ui` 2.3.0.
- Motor mínimo: 1.26.60.

## Cobertura nova de recuperação
1. Falha de escrita do checkpoint depois de uma coluna editada: o journal pendente permanece e a retomada pula valores já aplicados.
2. Interrupção depois da primeira escrita da coluna, com leitura temporariamente indisponível: a retomada verifica o valor depois da escrita e não o repete.
3. Alteração do bloco durante a pausa: a retomada reconhece conflito, preserva o bloco mais recente e conclui sem payload.
4. Scheduler indisponível: nenhuma liberação ocorre durante a pausa; o progresso é retomado após o scheduler voltar.
5. Chunk/coluna indisponível: o diário mantém a tarefa pendente e só progride quando os blocos podem ser conferidos.
6. Reinicialização simulada no estágio `payload_started`: a liberação não é repetida, prevenindo fragmentos e entidades duplicados.
7. Operação persistida adulterada (ex.: tentativa de colocar TNT): o diário é bloqueado antes de qualquer alteração do terreno.
8. Testes de regressão: proteção de construções, crateras incompletas, capacidade de armazenamento, coordenadas, itens, habilidades, Venom, modelos, animações e os 147 áudios.

## Integridade do pacote / preservação
- UUIDs de cabeçalho, módulos e dependências mantidos.
- Resource Pack comparado arquivo a arquivo com 1.6.39: somente `manifest.json` foi alterado; os demais recursos são idênticos.
- 147 OGGs decodificados por FFmpeg sem erro; 144 PNGs passaram na verificação de integridade.
- Nenhum modelo, textura, animação, controlador, áudio, item, habilidade ou diálogo foi modificado.
- Behavior Pack, Resource Pack, MCADDON e ZIP-fonte reabertos; todos os CRCs passaram e os manifestos internos foram confirmados em 1.6.40. Os hashes SHA-256 estão no arquivo de checksums da distribuição.

## Sem validação no motor Minecraft
- Não foi executado Minecraft Bedrock Android 1.26.66.1 nesta sessão.
- A simulação não comprova que a Engine mantenha o callback/agenda ou dynamic properties em todos os casos de chunk unload, encerramento forçado ou reinício do mundo.
- Também não comprova desempenho real em celular, áudio/renderização ou efeitos visuais.

## Estado do projeto
- Fase 1 — meteoros e impacto: **em andamento**.
- Fase 2 — núcleo persistente/incubação: **não iniciada**.
- A recuperação persistente está implementada e testada por mocks; runtime real continua pendente.

## Trade-off importante
A etapa do payload usa at-most-once. Se o jogo fechar depois de `payload_started`, o addon não tenta gerar os mesmos fragmentos/simbiontes novamente, pois não há confirmação de quais chamadas de spawn foram concluídas. Isso evita duplicatas, mas pode deixar o conteúdo parcial ou ausente nesse caso raro.
