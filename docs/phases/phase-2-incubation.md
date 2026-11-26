# Fase 2 — Núcleo do meteoro e incubação

Status: **em andamento na 1.6.45**.

## Objetivo
Um impacto deixa um núcleo persistente que amadurece em etapas e só depois libera a gosma livre `ss:symbiote`. A fase inclui identidade biológica, ambiente, aparência, interação, nascimento seguro e recuperação.

## Estrutura persistente
- A 1.6.43 introduziu `ss:meteor_core` como entidade persistente; entidades antigas continuam compatíveis.
- Desde a 1.6.44, novos impactos usam `ss:meteor_core_block`, bloco customizado com propriedades dinâmicas individuais.
- O bloco guarda ID, perfil/espécie, estado previsto, ambiente, progresso, intenção de nascimento e status de liberação.
- O índice mundial guarda coordenadas sem varrer o mundo; tem limite de 256 entradas.
- O armazenamento individual é verificado contra 1 KB. O bloco é imóvel para pistões.
- `minecraft:tick` chama a lógica a cada 20 ticks. O progresso pausa enquanto o chunk não está sendo processado.

## Ambiente atual — 1.6.45
- Bioma atual consultado na posição do núcleo a cada tick.
- Água líquida nos seis blocos adjacentes aplica fator **0,65**.
- Fontes ativas de calor reconhecidas nos seis blocos adjacentes aplicam fator **1,12**.
- O modificador do bioma continua ativo; taxa final fica limitada entre **0,35 e 1,5**.
- Nível de luz é salvo e exibido na investigação, mas **não altera o ritmo** nesta versão.
- Amostragem acompanha o mundo carregado; chunks descarregados pausam a incubação.

Não é uma simulação térmica completa: o sistema reconhece blocos de calor específicos e adjacentes, não temperatura ambiente em graus ou exposição solar.

## Aparência e nascimento — 1.6.45
A mesma forma do bloco é mantida. Texturas por estágio deixam as fissuras e o brilho mais evidentes. A sequência é `sealed → awakening → active → ready → rupturing → released`; `uncertain` continua sendo um estado de segurança.

Ao atingir 100%, o núcleo passa por uma sequência de aproximadamente três segundos: indica que está maduro, começa a romper e só depois libera a gosma. A emissão de luz varia por estágio e fica limitada a 7.

**Limite de modelo:** o bloco ainda usa `minecraft:geometry.full_block` e texturas pixel-art 16×16. A 1.6.45 não importou a malha 3D da referência externa.

## Investigação direta
- Botão direito no PC ou toque no celular chama `onPlayerInteract`.
- A mensagem mostra espécie/estado previstos, estágio, progresso, bioma, água/calor próximos, nível de luz e ritmo atual.
- Cooldown de dois segundos por jogador/núcleo.
- A investigação é informativa: não consome item e não acelera a incubação.
- `/scriptevent ss:investigate` e o painel administrativo continuam como diagnóstico geral.

## Liberação e compatibilidade
A intenção de liberação é persistida antes do spawn. A gosma livre recebe espécie, identidade e estado previstos. Confirmação e tag exclusiva evitam duplicatas em falhas de checkpoint. Quando não é possível confirmar o nascimento, o núcleo vira `uncertain` e não repete o spawn às cegas.

## Ainda falta desenvolver
1. Alimentação/estímulo e respostas biológicas por interação.
2. Regras de dano e exposição a fogo/som, além de destruição/interrupção do núcleo.
3. Recuperação e diagnóstico de núcleos órfãos ou incertos, sem apagar dados automaticamente.
4. Limites e comportamento com muitos núcleos simultâneos.
5. Testes longos de reinício, chunk unload/reload, multiplayer e desempenho Android.
6. Integração completa e validação real do nascimento para a gosma autônoma.
7. Refinamento do modelo 3D se a referência for adotada.

## Regras de segurança
- Nenhuma gosma nasce antes de `ready` e da sequência `rupturing`.
- Espécie e estado são persistidos e precisam ser confirmados na entidade.
- Uma tentativa de liberação nunca é repetida às cegas.
- O núcleo progride apenas enquanto seu chunk está carregado.
- Dados inválidos geram `uncertain`; não se inventa uma espécie de fallback.

## Testes automatizados
Na 1.6.45, **180 testes Node passaram**, incluindo classificação de biomas, água/calor/luz, taxa efetiva, persistência ambiental, sequência de ruptura, liberação e estado incerto. A checagem validou 70 arquivos JS/MJS, 37 JSONs e 147/147 referências de áudio. Testes com mocks não substituem execução no Bedrock real.
