# Fase 2 — Núcleo do meteoro e incubação

Status: **em andamento desde a 1.6.43**.

## Objetivo
Um impacto não deve liberar todos os organismos imediatamente. Ele deixa núcleos persistentes que amadurecem em etapas e depois liberam uma gosma com identidade e estado já definidos pelo meteoro.

## Implementação inicial 1.6.43 — formato legado
- A 1.6.43 introduziu a entidade persistente `ss:meteor_core`, separada da gosma `ss:symbiote`.
- Novos impactos daquela versão criavam núcleos-entidade, que passaram a ser tratados como formato legado na 1.6.44.
- Entidades `ss:meteor_core` já existentes em mundos antigos continuam processadas pelo ciclo de compatibilidade; não são apagadas nem confundidas com o bloco novo.

## Implementação 1.6.44 — bloco-núcleo real
- Novos impactos criam `ss:meteor_core_block`, um bloco customizado com `minecraft:block_entity` e `dynamic_properties: true`.
- Cada bloco salva seu próprio ID, perfil, estado pretendido, ambiente, progresso, duração e estado da liberação, sem depender de um único registro global para a incubação individual.
- O índice de mundo mantém as coordenadas/dimensões dos núcleos para diagnóstico sem varrer o mundo inteiro; núcleos em chunks indisponíveis são contados como descarregados.
- Estágios visuais: `sealed`, `awakening`, `active`, `ready`, `released` e `uncertain`.
- O componente nativo `minecraft:tick` dispara `onTick` a cada 20 ticks; o progresso só muda quando o motor processa o bloco carregado.
- Tempo-base: 6.000 ticks (cerca de cinco minutos no tempo padrão); taxas iniciais continuam adaptadas ao perfil ambiental.
- Propriedades do bloco são verificadas por leitura e o tamanho total é conferido contra o limite documentado de 1 KB por bloco.
- O bloco é imóvel para pistões, mantendo a correspondência entre suas propriedades e a posição no índice.
- Texturas próprias representam selado, despertando, ativo, pronto e incerto.

## Investigação por interação direta
- `onPlayerInteract` do componente de bloco é a forma normal de investigação.
- No PC: botão direito do mouse com o cursor no núcleo. No celular: tocar no bloco.
- A mensagem apresenta espécie prevista, estado biológico, estágio, porcentagem, ambiente e estado da liberação.
- A análise tem cooldown de dois segundos por jogador/núcleo, não altera progresso e não consome item.
- O comando `/scriptevent ss:investigate` fica como diagnóstico geral/compatibilidade; não é necessário para analisar o núcleo.

## Liberação e compatibilidade
- Ao chegar a `ready`, o núcleo grava `attempted` antes do spawn da gosma.
- A gosma livre `ss:symbiote` recebe espécie, estado de componente, identidade e metadados previstos pelo núcleo.
- Uma tag exclusiva reconhece o organismo já criado após falha de checkpoint. Resultados incertos não são repetidos automaticamente.
- Quando a gosma está confirmada, o bloco-núcleo é removido e sai do índice. Se não for possível confirmar o nascimento, ele fica `uncertain` para evitar duplicatas.
- Diários antigos da 1.6.41/1.6.42 com payload `symbiote` e núcleos-entidade da 1.6.43 continuam compatíveis.

## Ainda falta desenvolver
1. Reação a temperatura, luz, água e condições reais de bloco/bioma, além dos modificadores iniciais atuais.
2. Interação biológica além de investigar: alimentação/estímulo, recusa, aproximação ou outra resposta, depois de definir a biologia e o equilíbrio.
3. Efeitos visuais/sonoros próprios por estágio, animação/partículas e sinal claro de maturação; refinar as texturas atuais.
4. Regras de dano, exposição a fogo/som, destruição e recuperação do núcleo.
5. Limpeza/diagnóstico de núcleos órfãos ou com estado incerto, sem apagar dados automaticamente.
6. Testes longos de muitos núcleos simultâneos, persistência após reinício e comportamento em multiplayer.
7. Integração total com a fase livre, mantendo a distinção: núcleo = bloco incubado; gosma = entidade autônoma após a liberação.

## Regras de segurança
- Nenhuma gosma nasce enquanto o núcleo não chega ao estágio `ready`.
- A espécie e o estado são guardados no núcleo; a gosma liberada precisa receber e confirmar os mesmos dados.
- Uma entrada de liberação nunca é repetida às cegas.
- O núcleo progride apenas enquanto é processado em chunk carregado.
- Núcleos com dados inválidos são preservados como `uncertain`; não inventar uma espécie ou criar um organismo de fallback.

## Testes automatizados
A 1.6.43 cobre taxas ambientais, etapas, pausa de progresso, liberação, idempotência, estado incerto e compatibilidade de payload legado. A 1.6.44 acrescenta simulação de `onPlayerInteract`/`onTick`, análise sem avanço, cooldown por jogador/núcleo, armazenamento individual do bloco, limite de 1 KB, índice de blocos carregados/descarregados, textura de cada estágio e imobilidade por pistões. A bateria geral ficou em 175 testes aprovados; testes Node não substituem validação real dentro do Bedrock.
