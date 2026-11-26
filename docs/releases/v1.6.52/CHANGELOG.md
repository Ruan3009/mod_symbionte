# Symbiote Spider 1.6.52 — Selectable Core Recovery

- Controle Symbiote abre lista paginada de núcleos recuperáveis; não escolhe mais automaticamente apenas o mais próximo.
- Cada candidato mostra perfil, estágio, progresso percentual, reserva, distância e coordenadas.
- Sete entradas por página, ordenadas por distância.
- Seleção pelo ID do snapshot; a operação relê o diário e revalida dimensão, raio, dados, chunk e posição antes de restaurar.
- Mudança de posição entre listagem e seleção resulta em recusa; nenhum bloco é sobrescrito.
- Distância máxima de 48 blocos imposta na função de recuperação, independentemente do chamador.
- Rotina anterior de recuperar o mais próximo mantida para compatibilidade e usa o novo fluxo comum.
- Incubação, alimentação, fogo/som, scheduler e geometria Void Meteor preservados.
- 227 testes aprovados, 0 falhas; 72 JS/MJS, 38 JSON, 147/147 referências de áudio.
