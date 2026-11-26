# Symbiote Spider 1.6.49 — Interactable Recovery & Core Integrity

- Corrigido o callback de interação real: clique/toque agora usa a rotina unificada para inspeção, alimentação e recuperação.
- A alimentação com `ss:meteor_fragment` é acionada pelo evento do bloco; +8 de reserva até 40, com consumo de um item confirmado.
- Análise exibe reserva e energia prevista, limitada a 100.
- Controle Symbiote no Criativo repara somente falhas específicas de índice após validar dados e temporizadores.
- Índice corrompido é preservado em backup; backup diferente nunca é sobrescrito.
- Poda remove apenas coordenadas carregadas que comprovadamente não são mais núcleo; chunks descarregados são preservados.
- Tentativas de nascimento prévias são reconciliadas por token/tag, nunca repetidas às cegas.
- `ss:core_release_attempted` é persistido antes da operação de spawn.
- 208 testes Node aprovados, 0 falhas. 72 JS/MJS, 37 JSON, 147/147 áudio.
- Teste Bedrock real pendente.
