# Fase 2 — Núcleo do meteoro e incubação

Status: **implementação concluída na 1.6.53; validada estruturalmente nos testes automatizados até 1.6.55. Validação no Bedrock real pendente e não bloqueia a fase 3**.

## Estrutura e incubação
- Entidade legada \`ss:meteor_core\` continua compatível.
- Novos impactos usam \`ss:meteor_core_block\`, com propriedades por bloco, índice mundial, tick nativo e limite de armazenamento de 1 KiB.
- Bioma, água e fontes reconhecidas de calor modificam a taxa; chunks não processados pausam o ciclo.
- Estágios \`sealed → awakening → active → ready → rupturing → released\`, mais \`uncertain\` e \`sterile\`.
- A ruptura dura cerca de 60 ticks; a gosma nasce somente após intenção persistida e confirmação por identidade/token.

## Alimentação e interação — 1.6.46–1.6.49
- Cada \`ss:meteor_fragment\` soma 8 pontos à reserva, até 40; a gosma nasce com \`min(100, 65 + reserva)\`.
- Alimentar não acelera a maturação nem reduz a ruptura.
- Clique/toque investiga ou alimenta; Controle Symbiote no Criativo realiza recuperação administrativa restrita.
- Snapshots individuais e índice têm rollback quando uma gravação parcial falha.

## Fogo e som no embrião — 1.6.50
- Chama ativa adjacente soma 22 pontos de exposição/s; aos 100, o núcleo fica \`sterile\` permanentemente e não libera gosma.
- A exposição diminui quando a chama cessa; lava, magma e temperatura isolada não contam como chama.
- Sino manual soma 14; Sonic Boom que atinge entidade próxima soma 40.
- A perturbação sônica decai 0,35/s; a partir de 28 pausa incubação e ruptura; abaixo do limite, retoma. Som não mata o embrião nem antecipa nascimento.

## Recuperação redundante e selecionável — 1.6.51–1.6.52
- Cada núcleo tem snapshot com ID, dimensão, coordenadas, estágio e propriedades biológicas.
- Snapshot e índice são gravados transacionalmente com rollback.
- Controle Symbiote no Criativo lista snapshots paginados, mostra espécie, estágio, progresso, reserva, distância e coordenadas, e permite escolher um ID.
- A operação revalida snapshot, dimensão, raio máximo de 48 blocos, chunk carregado e posição livre.
- Posição ocupada nunca é sobrescrita; progresso, temporizador e reserva são preservados.
- Núcleos estéreis ou com nascimento já tentado não são ressuscitados nem duplicados.

## Recuperação após interrupção — 1.6.53
- Ao recolocar o bloco, grava \`ss:core_restore_pending\` antes de limpar/reaplicar propriedades do snapshot.
- Se o script for interrompido logo após \`setType\`, o bloco sem ID é reconhecido como restauração parcial na coordenada de um snapshot válido.
- O menu identifica a restauração interrompida e oferece retry pelo mesmo snapshot.
- A restauração limpa apenas a whitelist de propriedades do núcleo; outro ID nunca é tocado.
- Falha durante limpeza, gravação de propriedade, estágio, limite de armazenamento ou encerramento do marcador tenta reverter o bloco para ar e mantém o snapshot para nova tentativa.
- Snapshots validam whitelist de chaves/tipos, números finitos, limites e coerência entre progresso/estágio/temporizador.
- Estado \`sterile\`, marcador de fogo letal, exposição letal, chaves/tipos desconhecidos e dados contraditórios são recusados.

## Escalabilidade e geometria — 1.6.51 preservadas
- Máximo de 256 núcleos por mundo.
- Fila deduplicada por dimensão/coordenada e até 16 processamentos por tick.
- Reconsulta do bloco antes de agir; diagnóstico apresenta fila, lote máximo, total processado e atraso.
- Geometria \`geometry.symbiote.meteor_core\`: oito cuboides grandes, base plana e projeções irregulares; extensão 29×26×29 px.
- Sete atlas 128×128 aumentam rachaduras roxas e brilho por estágio; geometria permanece igual.

## QA automatizado
- **235/235 testes aprovados, 0 falhas**.
- 72 JS/MJS, 38 JSON e 147/147 referências de áudio.
- Cobertura inclui reidratação do diário por nova instância simulada, chunk unload/reload, interrupção antes/depois do marcador, rollback e retry, ID diferente no mesmo local, snapshot estéril, chaves/tipos não reconhecidos e progressão inconsistente.
- Patch aplicado à fonte limpa 1.6.52 reproduziu exatamente 688 arquivos: 7 adicionados, 10 modificados, zero removidos.
- Testes usam mocks e não comprovam persistência/renderização/colisão reais do motor.

## Única pendência externa
A programação da fase 2 está concluída. Quando o Bedrock Android estiver disponível, será necessário validar criação/seleção, textura/iluminação, toque/alimentação, fogo/som, recuperação, reinício, chunk unload/reload, multiplayer, colisão e desempenho com 100–256 núcleos. Esses ensaios **não bloqueiam o início da fase 3**.
