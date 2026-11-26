# Fase 2 — Núcleo do meteoro e incubação

Status: **em andamento na 1.6.52; recuperação selecionável integrada e coberta por testes. Validação no Bedrock real ainda pendente.**

## Estrutura persistente e incubação
- Entidade legada `ss:meteor_core` continua compatível com mundos antigos.
- Novos impactos usam `ss:meteor_core_block`, com propriedades por bloco, índice mundial, tick nativo e limite de armazenamento de 1 KiB.
- O ciclo consulta bioma, água e fontes reconhecidas de calor; chunks descarregados pausam o progresso.
- Estágios `sealed → awakening → active → ready → rupturing → released`, além de `uncertain` e `sterile`.
- Ruptura dura cerca de 60 ticks; a gosma só nasce após intenção persistida e confirmação de identidade/token.

## Alimentação, interação e reação embrionária — 1.6.46–1.6.50
- Cada `ss:meteor_fragment` acrescenta 8 de reserva, até 40; a gosma recebe `min(100, 65 + reserva)`.
- Alimentar não acelera maturação nem reduz a ruptura.
- Clique/toque investiga ou alimenta; Controle Symbiote no Criativo solicita operações administrativas.
- Chama ativa adjacente acumula exposição até esterilizar o núcleo; som pausa incubação/ruptura sem matar o embrião nem adiantar o nascimento.

## Recuperação redundante — 1.6.51
- Snapshot por núcleo guarda ID, dimensão, coordenadas, estágio e propriedades biológicas.
- Snapshot e índice têm rollback em falhas parciais.
- Controle Symbiote recupera na posição original, só com chunk carregado e espaço livre.
- Posição ocupada nunca é sobrescrita; progresso, temporizador e reserva são preservados.
- Núcleos estéreis, dados inválidos e nascimentos já tentados não são ressuscitados nem duplicados.

## Recuperação selecionável — 1.6.52
- O Controle Symbiote no Criativo abre uma lista paginada de snapshots recuperáveis na dimensão atual, dentro do raio máximo de 48 blocos.
- Cada entrada mostra perfil, estágio, progresso percentual, reserva nutritiva, distância e coordenadas.
- A lista é ordenada por proximidade e mostra sete candidatos por página.
- O jogador escolhe o ID do núcleo; o sistema relê o diário e revalida snapshot, dimensão, distância, chunk carregado e posição imediatamente antes de restaurar.
- Se a posição tiver mudado enquanto o formulário estava aberto, a recuperação é recusada sem substituir blocos.
- A função anterior de recuperar o núcleo mais próximo continua disponível para compatibilidade, usando a mesma validação.

## Escalabilidade e geometria (1.6.51 preservadas)
- Máximo de 256 núcleos por mundo; fila deduplicada por dimensão/coordenada; até 16 processados por tick.
- Modelo `geometry.symbiote.meteor_core`: oito cuboides grandes, base plana, extensão 29×26×29 px.
- Sete atlas de 128×128; rachaduras roxas e brilho aumentam por estágio; geometria não muda.

## QA automatizado
- **227/227 testes aprovados**, 0 falhas.
- 72 JS/MJS, 38 JSON e 147/147 referências de áudio.
- Novos testes: listagem de múltiplos órfãos, ordenação/resumo, recuperação do ID escolhido, posição alterada após abrir lista, limite de 48 blocos e modo Criativo obrigatório.
- Patch reconstruído a partir da fonte 1.6.51: 681 arquivos, 20 adicionados, 11 modificados, zero removidos; nenhuma diferença.

## Ainda exige teste real
Persistência após reinício e chunk unload/reload; multiplayer; renderização, colisão e escala no Bedrock Android; medição de desempenho com 100–256 núcleos; recuperação quando chunk ou posição não estão disponíveis.
