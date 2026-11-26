# Fase 2 — Núcleo do meteoro e incubação

Status: **em andamento na 1.6.49**.

## Estrutura persistente
- A 1.6.43 introduziu a entidade legada `ss:meteor_core`; mundos antigos continuam compatíveis.
- Desde a 1.6.44, novos impactos usam `ss:meteor_core_block`, com propriedades dinâmicas individuais, tick nativo a cada 20 ticks e índice mundial de coordenadas (limite 256).
- O bloco guarda identidade do impacto, perfil/espécie, estado pretendido, ambiente, progresso, duração, intenção de liberação e dados de recuperação.
- O armazenamento por bloco é verificado contra 1 KB; o bloco é imóvel para pistões.
- O progresso pausa quando o chunk não está sendo processado.

## Ambiente, estágios e nascimento — 1.6.45
- Consulta bioma, água e fontes reconhecidas de calor nos seis blocos adjacentes.
- Água próxima aplica fator 0,65; fonte ativa de calor próxima aplica 1,12; com o perfil do bioma, o fator final fica entre 0,35 e 1,5.
- Luz é registrada e exibida na investigação, mas não altera o ritmo. Não é uma simulação térmica completa.
- Estágios: `sealed → awakening → active → ready → rupturing → released`; `uncertain` é o estado conservador.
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
- Se a entrada do índice mundial sumir e o núcleo existir, o tick tenta reindexar sem alterar progresso, estágio ou reserva.
- Se o índice estiver inválido, inacessível ou cheio, o núcleo passa a `uncertain`, preservando propriedades.

## Auditoria de interação e recuperação — 1.6.49
- O callback de interação real agora usa uma rotina integrada para inspeção, alimentação e reconciliação. Corrige o bug em que o callback chamava apenas a inspeção, apesar da função de alimentação existir.
- Mão vazia/outro item: mostra identidade, estágio, progresso, ambiente, reserva e energia prevista, limitada a 100.
- `ss:meteor_fragment`: alimenta o núcleo e confirma o consumo de exatamente um item antes de concluir.
- `ss:symbiote_settings` no modo Criativo: solicita reconciliação de núcleos `uncertain`.
- Só repara causas explicitamente ligadas ao índice mundial e após validar ID, espécie, estado, progresso, duração, reserva e temporizador.
- Índice malformado: conteúdo original é preservado em `ss:meteor_core_block_index_backup_v1` antes de reconstruir a entrada mínima. Um backup diferente nunca é sobrescrito.
- Índice cheio: remove apenas entradas de blocos carregados e comprovadamente não-core. Registros de chunks descarregados são mantidos.
- Tentativa de nascimento anterior: procura a gosma com token/tag exclusivo; se não encontrar, permanece `uncertain`. Não cria um segundo nascimento.
- Erros biológicos, identidade incompleta e temporizadores contraditórios não são resetados.

## Ainda falta
1. Diagnóstico/exportação avançada do backup e reconciliação manual de falhas não reparáveis, sem apagar dados.
2. Resposta específica do núcleo embrionário a fogo e som.
3. Recuperação de núcleos cujo bloco foi removido por explosão/edição externa e limites para muitos núcleos.
4. Testes de reinício, chunk unload/reload, multiplayer, troca de dimensão e desempenho Android.
5. Importar/adaptar a geometria Void Meteor e intensificar as rachaduras roxas por estágio sem alterar a silhueta.
6. Validação real dentro do Bedrock Android.

## Testes automatizados
Na 1.6.49, **208 testes passaram, 0 falhas**. A cobertura inclui a integração do callback real de toque, alimentação, energia prevista, backup exato, conflito de backup, poda de entradas obsoletas carregadas, recuperação pelo evento registrado, permissões Criativo, causas não reparáveis e proteção contra segundo nascimento. Verificação: 72 JS/MJS, 37 JSONs, 147/147 referências de áudio. Testes com mocks não validam runtime real.
