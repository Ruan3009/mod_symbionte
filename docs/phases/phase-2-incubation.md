# Fase 2 — Núcleo do meteoro e incubação

Status: **em andamento desde a 1.6.43**.

## Objetivo
Um impacto não deve liberar todos os organismos imediatamente. Ele deixa núcleos persistentes que amadurecem em etapas e depois liberam uma gosma com identidade e estado já definidos pelo meteoro.

## Implementação inicial 1.6.43
- Nova entidade `ss:meteor_core`, persistente e separada da gosma `ss:symbiote`.
- Novos impactos passam a gerar núcleos em vez de criar as gosmas diretamente. Fragmentos secundários continuam existindo.
- O núcleo armazena ID, perfil de simbionte, estado pretendido, ambiente, progresso, duração, último checkpoint e estado de liberação.
- Estágios: `sealed`, `awakening`, `active`, `ready`, `released` e `uncertain`.
- Tempo-base de incubação: 6.000 ticks (cerca de cinco minutos no tempo de jogo padrão); o perfil ambiental altera a taxa.
- Progresso avança apenas quando a entidade está carregada e o ciclo de script a processa. Chunk descarregado pausa; reinício retoma o progresso salvo, sem conceder progresso offline.
- A intenção de liberação é persistida antes de criar a gosma. Uma tag exclusiva permite reconhecer a gosma já criada após falha de checkpoint.
- Uma tentativa sem resultado confirmável fica `uncertain` e não é repetida automaticamente.
- `/scriptevent ss:investigate` informa espécie prevista, estágio, porcentagem de incubação e estado de liberação.
- Diários de impacto antigos 1.6.41/1.6.42 que já possuem payload `symbiote` continuam compatíveis e são concluídos pelo protocolo antigo; só novos impactos usam núcleos.

## Ainda falta desenvolver
1. Reação a temperatura, luz, água e condições reais de bloco/bioma, além do primeiro modificador por bioma.
2. Interação com o núcleo: investigação mais profunda, alimentação/estímulo ou outras ações somente depois de definir a biologia e equilibrar o ciclo.
3. Efeitos visuais/sonoros próprios por estágio e sinal claro de maturação; a geometria compacta de gosma é provisória.
4. Regra de dano, exposição a fogo/som, destruição e recuperação do núcleo.
5. Limpeza/diagnóstico de núcleos órfãos ou com estado incerto, sem apagar dados automaticamente.
6. Testes longos de muitos núcleos simultâneos, persistência após reinício e comportamento em multiplayer.
7. Integração com o início da fase livre, sem confundir núcleo com gosma autônoma.

## Regras de segurança
- Nenhuma gosma nasce enquanto o núcleo não chega ao estágio `ready`.
- A espécie e o estado são guardados no núcleo; a gosma liberada precisa receber e confirmar os mesmos dados.
- Uma entrada de liberação nunca é repetida às cegas.
- O núcleo progride apenas enquanto é processado em chunk carregado.
- Núcleos com dados inválidos são preservados como `uncertain`; não inventar uma espécie ou criar um organismo de fallback.

## Testes automatizados
A 1.6.43 acrescenta testes de transição, modificador ambiental, pausa de progresso, liberação, idempotência, estado incerto, falha de propriedades e migração do payload antigo. Testes Node não substituem validação real dentro do Bedrock.