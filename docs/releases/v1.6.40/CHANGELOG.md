# Symbiote Spider 1.6.40 — Persistent Impact Recovery

Continuação direta da 1.6.39. A fase 1 continua aberta; esta atualização acrescenta um diário persistente por impacto para recuperar crateras interrompidas sem repetir alterações já concluídas.

## Recuperação persistente
- Cada impacto recebe uma identidade e um diário único salvo em uma propriedade dinâmica do mundo.
- O diário registra dimensão, centro, perfil ambiental, sequência determinística de colunas, progresso, estatísticas e eventual coluna pendente.
- Antes de editar uma coluna, o addon persiste a lista exata de alterações `bloco atual → bloco esperado`.
- Depois da edição, cada bloco é relido e conferido antes de avançar o cursor persistente.
- Se a execução parar depois de uma escrita, a retomada reconhece o valor final e pula esse bloco, em vez de escrevê-lo novamente.
- Se o chunk ficar indisponível ou o scheduler falhar, o diário mantém a coluna pendente e tenta retomar no próximo ciclo de recuperação.
- Se o bloco tiver sido alterado por jogador ou outro sistema, o addon não o sobrescreve: marca a coluna como conflitante/incompleta e suprime fragmentos e simbiontes.
- Só um impacto pode estar ativo/pendente no mundo por vez; novos impactos automáticos e manuais ficam bloqueados durante a recuperação.

## Integridade do diário
- A validação confere versão, dimensão, ambiente, raio correspondente ao tipo de meteoro, sequência de detritos, limites do cursor, estatísticas e correspondência da tarefa pendente.
- Cada operação persistida precisa pertencer à lista autorizada de ações de cratera: limpar folhagem natural, escavar terreno natural ou colocar o material esperado no piso/borda.
- Um diário corrompido, grande demais ou estruturalmente inválido ativa uma trava de integridade independente. O registro original é preservado para auditoria e nenhum impacto novo é iniciado.
- O encerramento da propriedade dinâmica usa `null`, forma documentada pela Script API estável para remover uma propriedade.

## Liberação de fragmentos e simbiontes
- Antes de iniciar a liberação do conteúdo, o estágio `payload_started` é persistido.
- Isso garante comportamento **at-most-once**: depois de uma reinicialização, o addon nunca repete a liberação do mesmo impacto, evitando duplicar fragmentos/entidades.
- Trade-off explícito: se o mundo fechar durante essa etapa, a liberação pode ficar parcial ou não ocorrer. O addon prefere não duplicar entidades a repetir a etapa inteira sem saber o que já foi gerado.

## Diagnóstico
O diagnóstico do sistema passa a mostrar o estado do diário: ocioso, em recuperação com cursor/total, ou bloqueado por falha de integridade.

## Testes adicionados
- Retomada idempotente depois de falha no checkpoint após uma escrita.
- Retomada de uma coluna parcialmente escrita quando uma leitura fica indisponível.
- Não sobrescrita de um bloco alterado durante a pausa.
- Liberação at-most-once depois de interrupção durante o payload.
- Trava fail-closed para diário com operação de bloco não autorizada.

## Preservação
- Nenhum modelo, geometria, textura, animação, controlador, item, habilidade, diálogo ou áudio foi alterado.
- O Resource Pack recebe somente a atualização de versão/descrição do manifesto; os demais arquivos são comparados byte a byte com a 1.6.39.
- UUIDs e dependências BP/RP são preservados.

## Limitações
Testes Node com mocks verificam as regras de retomada e falha, mas não provam o comportamento real do motor Bedrock ao descarregar e recarregar chunks, persistir dynamic properties após fechar o mundo ou executar o scheduler no Android. A fase 1 permanece em andamento e a fase 2 não começou.
