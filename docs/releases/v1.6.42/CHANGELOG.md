# Symbiote Spider 1.6.42 — Entity State Alignment

Continuação da 1.6.41, concentrada em corrigir o estado real das gosmas liberadas por meteoros e endurecer a confirmação da inicialização.

## Correção do estado da entidade
- `ss:state` é uma propriedade de componente declarada em `entities/symbiote.json`; ciclo de vida, autonomia e diagnóstico leem esse estado com `getProperty`.
- Versões anteriores à 1.6.42 gravavam o estado escolhido pelo meteoro numa propriedade dinâmica homônima. Isso criava dois valores distintos e podia fazer uma gosma planejada como adormecida/agressiva nascer ativa.
- O spawn agora usa `setProperty("ss:state", entry.state)` e confere o valor por leitura antes de marcar a entidade para recuperação.
- `investigate` e `awakenNearby` consultam e alteram o estado de componente utilizado pela IA.

## Identidade visual e inicialização segura
- A espécie visual `ss:species` é atribuída usando `VISUAL_IDS` e verificada antes da tag de recuperação.
- A identidade taxonômica (`ss:id`, `ss:profile_id`, tipo, espécie, nome individual e função) precisa ser lida de volta com os valores esperados.
- As propriedades dinâmicas essenciais do fragmento/simbionte são gravadas e conferidas.
- A tag exclusiva só é aplicada depois de concluir a configuração. Se uma propriedade essencial falhar, a entidade incompleta é removida quando possível, a entrada fica `uncertain` e não é repetida às cegas.
- A gravação/leitura do marcador de recuperação também é confirmada com `hasTag` quando disponível.
- Os 32 perfis da lista possuem seletores visuais exclusivos dentro do intervalo declarado pela entidade.

## Migração de mundos da 1.6.41
- Estados legados gravados dinamicamente em `ss:state` são transferidos para a propriedade de componente real durante a sincronização periódica da espécie.
- Um marcador persistente impede que um estado antigo seja reaplicado depois que a gosma mudar de comportamento.
- A propriedade dinâmica antiga é limpa quando possível; falhas deixam o dado disponível para nova tentativa sem permitir que o valor antigo substitua estados posteriores após migração confirmada.

## Testes
- Estado de componente e índice visual corretos em simbiontes nascidos de meteoros.
- Falha de inicialização remove a entidade parcialmente configurada quando possível e registra resultado incerto.
- Despertar consulta o estado de componente, mesmo diante de um valor dinâmico conflitante.
- Migração legada transfere estado, remove a chave sombra e não reaplica valor obsoleto.
- Falha de migração preserva o dado para nova tentativa.
- Todos os 32 perfis têm seletores visuais únicos dentro do intervalo permitido.

## Verificações
- `npm test`: **151 aprovados, 0 falhas**.
- `npm run check`: **68 arquivos JS/MJS**, **33 JSONs**, manifests/dependências e **147/147** referências de áudio válidas.
- UUIDs BP/RP e versões de API estáveis preservados; versões dos packs atualizadas para 1.6.42.
- Resource Pack comparado com a 1.6.41: somente `manifest.json` mudou; modelos, texturas, animações, controladores e áudios permanecem idênticos.

## Limitações
Os testes usam Node e mocks da Script API. Não houve execução dentro do Minecraft Bedrock Android 1.26.66.1. A fase 1 permanece em andamento e a fase 2 ainda não começou.
