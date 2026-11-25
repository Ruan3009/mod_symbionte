# Symbiote Spider 1.6.41 — Per-Entity Impact Payload Recovery

Continuação direta da 1.6.40. A fase 1 continua aberta. Esta atualização divide a liberação final do impacto em entradas persistentes independentes para cada fragmento e cada simbionte.

## Liberação item por item
- O plano de conteúdo (tipo, posição, perfil/estado e identificador da entidade) é criado e persistido antes de iniciar qualquer spawn.
- Cada entrada passa por estados próprios: `pending`, `attempted`, `spawned` ou `uncertain`.
- A intenção `attempted` é salva antes de chamar `spawnItem` ou `spawnEntity`. Se essa gravação falhar, a chamada de spawn não acontece.
- Depois de criar e configurar o fragmento/simbionte, o addon adiciona uma tag exclusiva derivada do ID do impacto e do índice da entrada.
- Se o checkpoint final falhar depois da criação, a retomada procura a tag e reconhece a entidade existente, sem gerar outra.
- Se uma entrada foi tentada, mas a entidade marcada não puder ser confirmada, ela passa a `uncertain` e nunca é repetida às cegas. As demais entradas ainda pendentes continuam normalmente.
- O diagnóstico mostra o progresso do conteúdo e quantas entradas estão confirmadas ou incertas.

## Compatibilidade e integridade
- Novos diários usam versão 2 do formato persistente e validam IDs/tag, índices, tipos, limites de quantidade, coordenadas, perfil e estado de cada entrada.
- Diários de cratera da 1.6.40 ainda são aceitos e atualizados antes da liberação.
- Diários legados da 1.6.40 que já estavam em `payload_started` mantêm a regra antiga de não repetir o conteúdo.
- Um plano de payload adulterado ou inválido ativa a trava fail-closed e preserva o registro original.

## Limite técnico deliberado
A API não oferece uma transação atômica que combine a criação de uma entidade, a adição de uma tag e a gravação do diário do mundo. Se o jogo fechar exatamente entre a criação e a aplicação/serialização da tag, aquela entrada pode ficar incerta ou faltar; ela não será repetida automaticamente. A mudança reduz a perda de conteúdo: entradas comprovadamente pendentes continuam, e entidades marcadas são reconhecidas. Ela não promete entrega exatamente-uma-vez em todos os encerramentos abruptos.

## Testes adicionados
- Falha antes do spawn: nenhum fragmento/organismo surge antes da intenção ser salva; a entrada pendente é retomada depois.
- Entidade já marcada com falha no checkpoint seguinte: a retomada reconhece o token e não duplica a entidade.
- Entidade tentada e ausente: a entrada fica incerta e não é criada novamente, enquanto as outras pendentes continuam.
- Migração de diário legado 1.6.40 em `payload_started` sem repetição.
- Validação estrita de payload e regressão dos sistemas anteriores.

## Preservação
Nenhum modelo, geometria, textura, animação, controlador, áudio, item ou habilidade foi alterado. O Resource Pack recebe apenas a nova versão no manifesto; os demais arquivos permanecem byte a byte idênticos à 1.6.40. UUIDs e dependências são mantidos.

## Limitações
Os testes Node utilizam mocks da Script API. Eles não comprovam persistência real de tags de entidades, dynamic properties, chunk unload/reload, scheduler Android ou comportamento no motor Bedrock. A fase 1 continua em andamento; fase 2 ainda não iniciada.
