# Fase 2 — estado 1.6.52

**Recuperação selecionável implementada e coberta por testes; fase ainda não validada dentro do Bedrock.**

- Lista paginada de núcleos órfãos recuperáveis no raio de 48 blocos.
- Cada entrada identifica perfil, estágio, progresso, reserva, distância e coordenadas.
- O jogador escolhe o ID específico; seleção revalida snapshot, dimensão, chunk e posição.
- Posição ocupada nunca é sobrescrita; progresso, temporizador e reserva são mantidos.
- Nascimento já tentado não é repetido.
- Sete entradas por página, ordenadas por proximidade.

Sistemas anteriores preservados: incubação ambiental, alimentação, fogo/som no embrião, recuperação redundante, 256 núcleos por mundo, 16 processados por tick e geometria Void Meteor com oito cuboides.

QA: 227 testes aprovados, 0 falhas; 72 JS/MJS, 38 JSON, 147/147 áudios. Overlay da 1.6.51 reproduz 681 arquivos sem diferenças. Bedrock real ainda não executado.
