# Symbiote Spider 1.6.40 — recuperação persistente de impactos

A versão 1.6.40 continua a fase 1 e adiciona um diário persistente para que o meteoro consiga retomar uma cratera interrompida.

## O que mudou
- O progresso do impacto é salvo por coluna.
- A intenção exata de alteração de blocos é gravada antes de editar o terreno.
- Na retomada, blocos que já estão no estado esperado não são escritos novamente.
- Chunk indisponível ou falha no scheduler pausa o impacto e preserva a tarefa pendente.
- Um bloco modificado pelo jogador durante a pausa não é sobrescrito; o impacto fica incompleto e não libera o conteúdo.
- Dados persistidos inválidos ativam uma trava de integridade e impedem novos meteoros.
- O diagnóstico mostra o estado da recuperação.

## Sobre fragmentos e gosmas
O marcador `payload_started` é salvo antes da liberação. Assim, uma retomada nunca repete o mesmo payload e não duplica entidades. Caso o mundo feche no meio dessa etapa, parte do payload pode faltar; essa escolha prioriza não criar duplicatas.

## Instalação
Importe `SymbioteSpider_v1.6.40_PersistentImpactRecovery.mcaddon` e ative os dois packs no mundo. Faça backup do mundo antes de atualizar.

## Validação
- 138 testes automatizados passaram.
- 66 scripts e 33 JSONs passaram na checagem estrutural.
- 147 referências de áudio válidas.
- Nenhum recurso visual ou sonoro foi alterado fora do manifesto do Resource Pack.
- Ainda não houve execução dentro do Minecraft Bedrock Android 1.26.66.1; mocks não substituem teste real.

A fase 1 continua em andamento. A fase 2 ainda não começou.
