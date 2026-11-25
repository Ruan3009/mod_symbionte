# Fase 1 — Meteoros e impacto

Status: **em andamento**.

## Implementado até 1.6.40
- Perfis ambientais por bioma, com fallback por blocos.
- Cratera adaptativa, leitura de superfície, comportamento específico para água e liberação de gosma somente em superfície seca segura.
- Pré-validação e revalidação do centro; crateras em lotes; cancelamento seguro diante de falhas.
- Marcação persistente de construções por coluna, migração e indexação.
- Proteção fail-closed em falhas de leitura/gravação e JSON corrompido.
- Ao exceder a capacidade das marcas de construções, uma trava persistente global bloqueia os meteoros sem descartar proteções antigas.
- Colunas periféricas sem leitura confiável são tratadas como incertas; falhas de escavação/piso/borda são incompletas.
- Fragmentos e simbiontes só são liberados com centro concluído e sem coluna incerta/incompleta; árvores naturais reconhecidas são exclusões intencionais.
- Diário persistente por impacto: identidade do meteoro, dimensão, centro, perfil ambiental, ordem determinística das colunas, cursor e tarefa pendente.
- Antes de alterar uma coluna, as operações exatas são gravadas como estado anterior → estado esperado; depois, os blocos são relidos e verificados antes do checkpoint.
- A retomada reconhece blocos que já chegaram ao estado esperado e não os escreve novamente.
- Falha de scheduler ou indisponibilidade temporária da coluna pausa a execução mantendo a tarefa pendente.
- Um bloco alterado durante a pausa não é sobrescrito; a coluna fica conflitante/incompleta e o conteúdo do meteoro não é liberado.
- Diário inválido ou adulterado ativa trava de integridade independente e impede novos meteoros.
- Diagnóstico mostra estado do diário, cursor/progresso ou trava de integridade.

## Testes e verificações 1.6.40
- `npm test`: **138 aprovados, 0 falhas**.
- `npm run check`: **66 arquivos JS/MJS** verificados e **33 JSONs** analisados.
- **147/147** referências/caminhos de áudio verificados.
- Simulações integradas usam o módulo de meteoros real com Script API falsa: falha de checkpoint, escrita parcial, bloco alterado durante pausa, scheduler/chunk indisponível, payload interrompido e diário adulterado.
- Patch 1.6.40 aplicado sobre a fonte 1.6.39 enviada pelo usuário: **520 arquivos comparados**, sem ausências, extras ou diferenças; testes e checks repetidos na árvore reconstruída.
- Resource Pack: somente `manifest.json` mudou; os demais recursos permaneceram idênticos à 1.6.39. Modelos, texturas, animações e áudios não foram alterados.
- Nenhuma execução dentro do Minecraft Bedrock Android foi feita nesta sessão.

## Limitações e riscos conhecidos
- Mocks não provam comportamento real do motor em descarregamento/recarregamento de chunks, persistência de propriedades dinâmicas após fechar o mundo, scheduler, efeitos ou desempenho Android.
- O estágio de conteúdo usa **at-most-once**: após salvar `payload_started`, uma reinicialização não repete os spawns. Isso impede duplicatas, mas uma interrupção no meio pode deixar o payload parcial ou ausente.
- A trava global por saturação de marcações de construção exige manutenção/auditoria explícita antes de ser removida.
- Marcas por eventos não identificam retroativamente toda construção antiga feita com blocos naturais.

## Critérios restantes
1. Confirmar no Bedrock os eventos de colocação/quebra e persistência após fechar/reabrir o mundo.
2. Testar biomas e impactos terrestres/aquáticos no motor.
3. Testar retomada após descarregar/recarregar chunks e reiniciar o mundo/script.
4. Verificar no jogo a retomada do scheduler, conflitos do terreno e ausência de duplicatas.
5. Observar desempenho no Android e comportamento em servidor/multiplayer, quando aplicável.
6. Confirmar efeitos visuais, sons e consulta de bioma em runtime.
7. Projetar manutenção segura para liberar a trava de saturação sem perder proteções.

A fase 2 (incubação persistente do núcleo) permanece não iniciada.
