# Fase 2 — Núcleo do meteoro e incubação

Status: **em andamento na 1.6.46**.

## Objetivo
Um impacto deixa um núcleo persistente que amadurece em etapas e só depois libera a gosma livre `ss:symbiote`. A fase inclui identidade biológica, ambiente, aparência, interação, nascimento seguro e recuperação.

## Estrutura persistente
- A 1.6.43 introduziu `ss:meteor_core` como entidade persistente. Essa entidade continua compatível com mundos antigos.
- Desde a 1.6.44, novos impactos usam `ss:meteor_core_block`, um bloco customizado com `minecraft:block_entity` e propriedades dinâmicas próprias.
- O bloco conserva ID, perfil/espécie, estado pretendido, ambiente, progresso, duração, intenção de nascimento e status da liberação.
- Um índice mundial permite listar coordenadas sem varrer todo o mundo. Ele distingue núcleos carregados/descarregados e tem limite de 256 entradas.
- O armazenamento por bloco é conferido contra 1 KB. O bloco é imóvel para pistões.
- O componente nativo `minecraft:tick` chama a lógica a cada 20 ticks. O progresso pausa quando o chunk não está sendo processado.

## Ambiente atual — 1.6.45 (mantido na 1.6.46)
- Bioma atual consultado a cada tick.
- Água líquida nos seis blocos adjacentes: fator **0,65**.
- Fonte ativa de calor nos seis blocos adjacentes: fator **1,12**.
- O modificador do bioma continua aplicado; a taxa final fica limitada entre **0,35 e 1,5**.
- O nível de luz é salvo e exibido na investigação, mas **não altera o ritmo** nesta versão.
- O progresso pausa enquanto o chunk não está sendo processado.
- Não é uma simulação térmica completa: a detecção usa blocos de calor reconhecidos, não graus de temperatura ou exposição solar.

## Aparência e nascimento — 1.6.45 (mantidos na 1.6.46)
A mesma forma é mantida. As texturas por estágio aumentam a presença das fissuras e do brilho. A sequência é `sealed → awakening → active → ready → rupturing → released`; `uncertain` é um estado de segurança.

Ao atingir 100%, o núcleo passa por aproximadamente três segundos de ruptura antes da liberação da gosma. O brilho por estágio fica limitado a 7.

**Limite de modelo:** ainda usa `minecraft:geometry.full_block` e textura pixel-art 16×16. A malha 3D da referência externa não foi importada.

## Alimentação biológica — 1.6.46
- Interagir segurando `ss:meteor_fragment` oferece um fragmento ao núcleo durante a incubação.
- Cada fragmento acrescenta **8 pontos** a `ss:core_nutrient_reserve`, com teto de **40**.
- A energia inicial da gosma é `min(100, 65 + reserva)`: sem fragmentos, 65; com cinco, 100.
- A alimentação não muda o progresso, a taxa ambiental ou os 60 ticks (aprox. 3 segundos) de ruptura.
- Núcleos `ready`, `rupturing`, `released` ou `uncertain` recusam fragmentos.
- Reserva e atualização do inventário são verificadas; falhas tentam reverter a operação. Dados inconsistentes levam a `uncertain` sem conceder alimento.
- Com a mão vazia ou outro item, a interação normal continua investigando e agora informa reserva e energia prevista ao nascer.
- Cooldown de 10 ticks por jogador/núcleo para evitar consumo repetido por botão pressionado.

## Investigação direta
- Botão direito no PC ou toque no celular chama `onPlayerInteract`.
- A mensagem mostra espécie/estado previstos, estágio, progresso, bioma, água/calor, luz, ritmo, reserva nutritiva e energia estimada.
- Cooldown de dois segundos por jogador/núcleo para investigação.
- A investigação não consome itens nem acelera a incubação.
- `/scriptevent ss:investigate` e painel administrativo continuam como diagnóstico geral.

## Liberação e compatibilidade
A intenção de liberação é persistida antes do spawn. A gosma livre recebe espécie, identidade e estado previstos. Confirmação e tag exclusiva evitam duplicatas em falhas de checkpoint. Quando não é possível confirmar o nascimento, o núcleo vira `uncertain`; a liberação não é repetida às cegas.

## Ainda falta desenvolver
1. Estímulos biológicos adicionais e respostas contextualizadas além da alimentação por fragmentos.
2. Reação a dano, fogo e som, além de destruição/interrupção do núcleo.
3. Recuperação de núcleos órfãos/incertos sem apagar dados automaticamente.
4. Limite e comportamento com muitos núcleos simultâneos.
5. Testes de reinício, descarregamento/recarregamento de chunks, multiplayer e desempenho Android.
6. Validação in-game de toque/interação, inventário, persistência, efeitos e nascimento da gosma.
7. Refinamento do modelo 3D se a referência visual for adotada.

## Regras de segurança
- Nenhuma gosma nasce antes de `ready` e da sequência `rupturing`.
- Espécie e estado são persistidos e precisam ser confirmados na entidade.
- Uma tentativa de liberação nunca é repetida às cegas.
- O núcleo progride apenas enquanto seu chunk está sendo processado.
- Dados inválidos geram `uncertain`; não se inventa uma espécie ou criatura de fallback.

## Testes automatizados
Na 1.6.46, **187 testes Node passaram**, incluindo alimentação, cooldown, limite nutritivo, recusa após maturação, falhas de inventário/persistência, transferência da reserva ao recém-nascido, ambiente, ruptura, liberação e estado incerto. A checagem validou 70 arquivos JS/MJS, 37 JSONs e 147/147 referências de áudio. Os testes usam mocks e **não substituem execução real dentro do Bedrock**.
