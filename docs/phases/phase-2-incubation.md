# Fase 2 — Núcleo do meteoro e incubação

Status: **em andamento na 1.6.50**.

## Estrutura persistente
- A 1.6.43 introduziu a entidade legada `ss:meteor_core`; mundos antigos continuam compatíveis.
- Desde a 1.6.44, novos impactos usam `ss:meteor_core_block`, com propriedades dinâmicas individuais, tick nativo a cada 20 ticks e índice mundial de coordenadas (limite 256).
- O bloco guarda identidade do impacto, perfil/espécie, estado pretendido, ambiente, progresso, duração, intenção de liberação e dados de recuperação. O armazenamento por bloco é conferido contra 1 KB.
- O progresso pausa quando o chunk não está sendo processado; pistões não movem o núcleo.

## Ambiente, estágios e nascimento — 1.6.45
- Consulta bioma, água e fontes reconhecidas de calor nos seis blocos adjacentes.
- Água próxima aplica fator 0,65; fonte ativa de calor próxima aplica 1,12; com o perfil do bioma, o fator final fica entre 0,35 e 1,5.
- A luz é registrada e exibida, mas não altera o ritmo; não há simulação térmica completa.
- Estágios: `sealed → awakening → active → ready → rupturing → released`, além de `uncertain` e `sterile`.
- Ao chegar a 100%, ruptura leva cerca de 60 ticks (três segundos); `ss:symbiote` só nasce ao final. Brilho máximo 7.

## Alimentação e interação — 1.6.46–1.6.49
- Cada `ss:meteor_fragment` acrescenta 8 pontos à reserva, até 40, transferidos como energia inicial da gosma (`min(100, 65 + reserva)`).
- Alimentar não acelera o progresso, não altera a taxa ambiental e não reduz a ruptura.
- O callback real de clique/toque chama a rotina integrada: mão vazia investiga, fragmento alimenta, Controle Symbiote no Criativo solicita reconciliação restrita.
- A transação confirma o consumo de exatamente um item; a análise mostra reserva e energia prevista.

## Integridade e recuperação — 1.6.47–1.6.49
- Mineração manual de `ss:meteor_core_block` é cancelada.
- Se a entrada do índice sumir, mas o núcleo existir, o tick tenta reindexar sem alterar progresso, estágio ou reserva.
- Índice malformado é copiado para backup antes da reconstrução; backup diferente nunca é sobrescrito. Coordenadas de chunks descarregados são preservadas.
- Núcleos `uncertain` só são reconciliados quando a causa é explicitamente uma falha do índice e os dados/timers são válidos.
- Tentativas de nascimento anteriores são reconciliadas por token/tag; nunca há segundo spawn automático.

## Reação embrionária a fogo e som — 1.6.50

### Fogo: esterilização permanente
- A cada tick nativo, verifica os seis blocos adjacentes.
- Chamas aceitas: `minecraft:fire`, `minecraft:soul_fire`, `minecraft:campfire` e `minecraft:soul_campfire`. Campfires com `extinguished=true` não contam.
- A exposição sobe **22 pontos por segundo**. Aos **100**, o núcleo grava `ss:core_fire_destroyed=true`, status `sterile` e estágio `sterile`.
- Núcleos esterilizados são terminais: não progridem, não liberam `ss:symbiote` e não podem ser recuperados pelo Controle Symbiote. Entidades-núcleo legadas já esterilizadas também permanecem terminais.
- Sem chama, exposição cai **1,5 ponto/s**. Lava, magma e temperatura isolada não contam.
- A textura `meteor_core_sterile.png` escurece a casca e apaga o brilho, sem mudar a geometria.

### Som: pausa sem matar o embrião
- Sino tocado manualmente até 16 blocos: **+14 pontos**.
- Sonic Boom reconhecido ao atingir uma entidade, com núcleo até 12 blocos da entidade atingida: **+40 pontos**.
- A perturbação decai **0,35 ponto/s** enquanto o chunk está sendo processado.
- A partir de **28**, pausa incubação e temporizador de ruptura; a partir de **65**, a severidade é reportada como alta.
- Abaixo de 28, o ciclo retoma do progresso/temporizador salvo. Som não destrói o embrião, não elimina reserva e não libera gosma antes da hora.
- Limitações: sino ativado por redstone/projétil não é detectado; Sonic Boom só é reconhecido quando atinge uma entidade.

## Investigação direta
A mensagem exibe perfil/estado, estágio, progresso, bioma, água/calor/chama, exposição de fogo, perturbação sônica, luz, ritmo, reserva e energia prevista. Quando o núcleo está pausado, explica a causa; quando há exposição à chama, informa risco de esterilização.

## Ainda falta
1. Diagnóstico/exportação avançada do backup e reconciliação de falhas não reparáveis sem apagar dados.
2. Recuperação redundante se o próprio bloco for removido por explosão/edição externa; após a remoção do block entity, os dados locais não podem ser reconstruídos sem cópia anterior.
3. Limite, carga e telemetria para muitos núcleos simultâneos.
4. Testes longos de reinício, chunk unload/reload, multiplayer, troca de dimensão e desempenho Android.
5. Importar/adaptar a geometria Void Meteor mantendo a mesma silhueta angular e alterando texturas/rachaduras/iluminação por estágio.
6. Validação real no Bedrock Android.

## Testes automatizados
Na 1.6.50, **218 testes passaram, 0 falhas** em duas execuções finais consecutivas. A cobertura inclui chama acumulativa e recuperação, campfire extinto, exclusão de lava/magma, estágio `sterile` terminal em bloco e entidade legada, bloqueio de recuperação de embrião queimado, pulsos de sino/Warden, pausa e retomada da incubação/ruptura e diagnóstico. Verificação: 72 JS/MJS, 37 JSONs e 147/147 referências de áudio. Testes Node usam mocks; não validam o runtime real.
