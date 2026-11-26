# Fase 2 — Núcleo do meteoro e incubação

Status: **em andamento na 1.6.51; as três prioridades técnicas foram implementadas, mas a validação Bedrock real ainda falta**.

## Estrutura e incubação
- A 1.6.43 introduziu a entidade legada ss:meteor_core; mundos antigos continuam compatíveis.
- Desde 1.6.44, novos impactos usam ss:meteor_core_block, com propriedades por bloco, índice mundial, tick nativo a cada 20 ticks e limite de 1 KiB.
- Ambiente (bioma, água e calor reconhecido) modifica a taxa; chunks não processados pausam o ciclo.
- Estágios: sealed → awakening → active → ready → rupturing → released, além de uncertain e sterile.
- Ruptura dura cerca de 60 ticks (três segundos); gosma só nasce ao final com identidade e token persistidos.

## Alimentação e interação — 1.6.46–1.6.49
- Cada ss:meteor_fragment soma 8 à reserva, até 40; gosma nasce com min(100, 65 + reserva).
- Alimentar não acelera maturação.
- Mão vazia investiga; fragmento alimenta; Controle Symbiote no Criativo solicita recuperação restrita.
- Snapshot e índice são persistidos com rollback quando uma das gravações falha.
- Nascimento já tentado é reconciliado por token/tag; nunca repetido às cegas.

## Reação embrionária a fogo e som — 1.6.50
- Chamas adjacentes ativas somam 22 pontos/s; aos 100, o núcleo vira sterile permanentemente e nunca libera gosma.
- Exposição cai 1,5/s quando a chama cessa; lava, magma e temperatura não contam.
- Sino manual soma 14; Sonic Boom que atinge entidade próxima soma 40.
- Perturbação decai 0,35/s; a partir de 28 pausa incubação e temporizador de ruptura; abaixo de 28 retoma. Som não mata embrião nem antecipa nascimento.

## Recuperação redundante — 1.6.51
- Snapshot individual guarda ID, dimensão, coordenadas, estágio e propriedades biológicas relevantes.
- Controle Symbiote no Criativo oferece recuperação até 48 blocos, na dimensão atual.
- Só restaura na coordenada original quando chunk está carregado e a posição está livre.
- Posição ocupada nunca é sobrescrita; progresso, reserva e estágio são preservados.
- Núcleo estéril ou com dados/timers inválidos não é ressuscitado.
- Se a tentativa de liberação já ocorreu, procura o descendente por token/tag e não cria outro.

## Orçamento de carga — 1.6.51
- Máximo de 256 núcleos por mundo.
- Fila deduplicada por dimensão/coordenada.
- Até 16 núcleos processados por tick de jogo.
- Reconsulta o bloco no mundo antes de agir; diagnóstico exibe fila, total, lote máximo e atraso.
- Teste automatizado com 40 núcleos confirma limite de lote, mas não mede FPS Android.

## Geometria Void Meteor — 1.6.51
- geometry.symbiote.meteor_core contém oito cuboides grandes, base plana e projeções irregulares.
- Extensão 29×26×29 px; mesma geometria em todos os estados.
- Sete atlas 128×128: sealed, awakening, active, ready, rupturing, uncertain, sterile.
- Fissuras roxas e brilho aumentam por estágio; sterile fica escuro e sem brilho.
- Reconstrução baseada nas três capturas fornecidas, não a malha Sketchfab original.

## Limites e validação restante
- Recuperação exige mesma dimensão, Criativo, raio de 48 blocos, chunk carregado e posição livre. Registros que não satisfazem isso ficam pendentes.
- Falha do próprio diário/snapshot ou remoção externa sem registro não pode ser reconstruída com dados inventados.
- Renderização e colisão não foram testadas dentro do Minecraft; modelo foi validado estruturalmente.
- Ainda falta medição real com muitos núcleos, reinício/chunk unload, multiplayer e desempenho Android.

## QA automatizado
**223 testes passaram, 0 falhas.** Check: 72 JS/MJS, 38 JSON e 147/147 referências de áudio. A suíte cobre rollback transacional, restauração de núcleo removido, posição ocupada, bloqueio após spawn tentado, scheduler com 40 núcleos e geometria/UV/atlas. O overlay foi aplicado a uma cópia limpa da 1.6.50 e reproduziu exatamente 661 arquivos. Testes Node usam mocks e não validam runtime real.
