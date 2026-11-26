# Fase 2 — Núcleo do meteoro e incubação

Status: **em andamento na 1.6.48**.

## Estrutura persistente
- A 1.6.43 introduziu a entidade legada `ss:meteor_core`; mundos antigos continuam compatíveis.
- Desde a 1.6.44, novos impactos usam `ss:meteor_core_block`, com propriedades dinâmicas individuais, tick nativo a cada 20 ticks e índice mundial de coordenadas (limite 256).
- O bloco guarda identidade do impacto, perfil/espécie, estado pretendido, ambiente, progresso, duração, intenção de liberação e dados de recuperação.
- O armazenamento por bloco é verificado contra 1 KB; o bloco não é movido por pistões.
- O progresso pausa quando o chunk não está sendo processado.

## Ambiente, estágios e nascimento — 1.6.45
- Consulta bioma, água e fontes reconhecidas de calor nos seis blocos adjacentes.
- Água próxima aplica fator 0,65; fonte ativa de calor próxima aplica 1,12; com o perfil do bioma, o fator final fica entre 0,35 e 1,5.
- Luz é registrada e exibida na investigação, mas não altera o ritmo. Não é uma simulação térmica completa.
- Estágios: `sealed → awakening → active → ready → rupturing → released`; `uncertain` é o estado conservador para falhas não resolvidas.
- Ao chegar a 100%, leva cerca de 60 ticks (três segundos) para romper; `ss:symbiote` só nasce ao final.
- O brilho por estágio fica limitado a 7.

## Alimentação — 1.6.46
- Segurando `ss:meteor_fragment`, o jogador pode alimentar o núcleo durante a incubação.
- Cada fragmento soma 8 pontos a `ss:core_nutrient_reserve`, até 40.
- A gosma nasce com `min(100, 65 + reserva)`.
- Alimentação não acelera progresso, não muda a taxa ambiental e não reduz a ruptura.
- Fragmentos são recusados nos estágios `ready`, `rupturing`, `released` e `uncertain`.
- Reserva é persistida e o consumo do inventário é verificado; falhas tentam reverter a operação.

## Integridade — 1.6.47
- Mineração manual de `ss:meteor_core_block` é cancelada para proteger dados.
- Se a entrada do índice mundial sumir e o núcleo ainda existir, o sistema tenta reindexar sem alterar progresso, estágio ou reserva.
- Se o índice estiver inválido, inacessível ou cheio, o núcleo passa a `uncertain`, preservando propriedades e sem uma nova liberação às cegas.

## Próximas conexões
1. Criar diagnóstico e reconciliação administrativa explícita para núcleos `uncertain`.
2. Implementar reações específicas do núcleo a dano, fogo e som sem fazer a gosma nascer prematuramente.
3. Recuperação de núcleos órfãos e limites para muitos núcleos.
4. Testes de reinício, descarregamento/recarregamento de chunks, multiplayer e desempenho Android.
5. Importar/adaptar a geometria Void Meteor. A forma deve manter a mesma silhueta e as rachaduras roxas devem crescer por textura/estágio.

## Testes automatizados
A bateria geral da 1.6.48 tem **198 testes aprovados, 0 falhas**. Verificação: 72 JS/MJS, 37 JSONs, 147/147 referências de áudio. Os testes usam mocks; não validam o runtime real do Minecraft. As fraquezas de fogo/som já foram conectadas à gosma viva na fase 5, mas a reação do núcleo incubando ainda está pendente.
