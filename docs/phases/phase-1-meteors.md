# Fase 1 — Meteoros e impacto

Status: **em andamento**.

## Implementado até 1.6.42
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
- O plano do payload é persistido por entrada independente para cada fragmento/simbionte, com estados `pending`, `attempted`, `spawned` e `uncertain`.
- A intenção de spawn é salva antes da chamada; tags exclusivas permitem localizar e reconhecer uma entidade se o checkpoint posterior falhar.
- Entradas tentadas sem confirmação não são repetidas automaticamente; demais entradas pendentes prosseguem.
- Diários de cratera da 1.6.40 migram para o novo formato; payloads legados já iniciados não são repetidos.
- Diagnóstico mostra estado do diário, cursor/progresso, payload confirmado/incerto ou trava de integridade.
- O estado dos simbiontes liberados agora é gravado na propriedade de componente `ss:state`, lida pela IA, e confirmado por leitura.
- A espécie visual é definida a partir de `VISUAL_IDS`; identidade e propriedades essenciais são verificadas antes da tag de recuperação.
- Valores dinâmicos `ss:state` legados da 1.6.41 são migrados antes do processamento normal do ciclo de vida.

## Testes e verificações 1.6.42
- `npm test`: **151 aprovados, 0 falhas**.
- `npm run check`: **68 arquivos JS/MJS** verificados e **33 JSONs** analisados.
- **147/147** referências/caminhos de áudio verificados.
- Simulações integradas usam o módulo de meteoros real com Script API falsa: falha de checkpoint, escrita parcial, bloco alterado durante pausa, scheduler/chunk indisponível, plano de payload por entidade, reconhecimento por tag, estado incerto, migração de diário antigo e diário adulterado.
- Patch 1.6.41 aplicado sobre uma cópia limpa da fonte 1.6.40: a árvore reconstruída foi comparada com a fonte final, sem arquivos ausentes, extras ou diferenças; testes e checks repetidos na árvore reconstruída.
- Resource Pack comparado com 1.6.40: somente `manifest.json` mudou; os demais recursos permaneceram idênticos. Modelos, texturas, animações e áudios não foram alterados.
- Nenhuma execução dentro do Minecraft Bedrock Android foi feita nesta sessão.

- Teste de consistência adicional: os 32 perfis têm seletores visuais únicos dentro do intervalo 0–31 de `ss:species`.\n\n## Limitações e riscos conhecidos
- Mocks não provam comportamento real do motor em descarregamento/recarregamento de chunks, persistência de propriedades dinâmicas após fechar o mundo, scheduler, efeitos ou desempenho Android.
- O estágio de conteúdo usa **at-most-once por entrada**. Uma entidade marcada é reconhecida após falha no checkpoint; uma entrada tentada sem confirmação fica incerta e não é repetida. Se o jogo fechar entre spawn e aplicação/serialização da tag, aquela entrada pode faltar ou ficar incerta. Isso não é exatamente-uma-vez.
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
\n\nA 1.6.42 também corrige a divergência antiga em `ss:state`: a propriedade dinâmica não era a mesma propriedade de componente consultada pelo ciclo de vida. Estados legados são migrados durante a sincronização periódica da espécie.\n