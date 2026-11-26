# Fase 2 — Núcleo do meteoro e incubação

Status: **em andamento na 1.6.47**.

## Estrutura persistente
- A 1.6.43 introduziu a entidade legada `ss:meteor_core`; mundos antigos continuam compatíveis.
- A 1.6.44 fez novos impactos criarem `ss:meteor_core_block`, com propriedades dinâmicas individuais, tick nativo a cada 20 ticks e índice mundial de coordenadas (limite 256).
- O bloco registra identidade do impacto, perfil/espécie, estado pretendido, progresso, ambiente, intenção de liberação e dados de recuperação. O armazenamento por bloco é conferido contra 1 KB.
- O progresso pausa quando o chunk não está sendo processado. O bloco é imóvel para pistões.

## Ambiente, estágios e nascimento — 1.6.45
- Consulta bioma, água e fontes reconhecidas de calor nos seis blocos adjacentes. Água próxima aplica fator 0,65; calor ativo próximo aplica 1,12. Com o perfil do bioma, a taxa final fica limitada entre 0,35 e 1,5.
- A luz é registrada e exibida na análise, mas não altera o ritmo. Não é uma simulação térmica completa.
- Estágios: `sealed → awakening → active → ready → rupturing → released`; `uncertain` é o estado conservador para falhas não resolvidas.
- A ruptura leva aproximadamente 60 ticks (três segundos); `ss:symbiote` só nasce no final, depois da intenção persistida e confirmação para evitar duplicatas.
- A forma ainda usa `minecraft:geometry.full_block` e textura 16×16. O modelo 3D Void Meteor continua pendente.

## Alimentação — 1.6.46
- Com `ss:meteor_fragment` na mão, o jogador pode alimentar o núcleo durante a incubação.
- Cada fragmento adiciona 8 pontos a `ss:core_nutrient_reserve`, até 40.
- A gosma nasce com `min(100, 65 + reserva)`.
- Isso não altera progresso, taxa ambiental nem tempo de ruptura. Núcleos prontos, rompendo, liberados ou incertos recusam fragmentos.
- A reserva é persistente e o consumo do inventário é verificado; falhas tentam reverter a operação.
- Mão vazia/outro item preserva a investigação normal por botão direito no PC ou toque no celular.

## Integridade e recuperação básica — 1.6.47
- `world.beforeEvents.playerBreakBlock` cancela mineração manual de `ss:meteor_core_block`; a ação avisa o jogador. Blocos comuns não são afetados.
- A cada tick, se o núcleo existir mas sua entrada estiver ausente, o sistema tenta reindexar sem alterar progresso, estágio ou reserva.
- Se o índice estiver malformado, inacessível ou cheio, o núcleo passa para `uncertain`. As propriedades biológicas permanecem no bloco; não há exclusão automática nem nova liberação às cegas.

## Ainda falta
1. Ferramenta administrativa de diagnóstico e reconciliação manual de estados `uncertain`.
2. Resposta a explosões, dano/interrupção e condições ambientais adversas.
3. Conectar fraquezas de fogo e som ao núcleo e à gosma.
4. Limites, carga de muitos núcleos, memória e desempenho.
5. Testes de reinício, chunk unload/reload, multiplayer e troca de dimensão.
6. Validação real dentro do Bedrock Android.
7. Importar/adaptar a geometria Void Meteor e fazer as rachaduras roxas crescerem sem mudar a silhueta durante os estágios.

## Testes automatizados
**190 testes passaram, 0 falhas**. A cobertura nova inclui mineração cancelada, preservação de blocos comuns, recuperação de entrada ausente e falha fechada para índice malformado. Verificação: 70 JS/MJS, 37 JSONs, 147/147 referências de áudio. Os testes usam mocks; não validam o runtime do Minecraft.
