# Symbiote Spider 1.6.47 — Core Integrity & Index Recovery

- Cancela mineração manual de `ss:meteor_core_block` para preservar dados biológicos.
- Se um núcleo existente perder sua entrada no índice, tenta reconstruir o registro sem alterar progresso, estágio ou reserva.
- Índice malformado/inacessível/cheio leva o núcleo a `uncertain`; não apaga propriedades nem libera gosma às cegas.
- Mantém a alimentação de fragmentos, incubação ambiental, ruptura, texturas e prevenção de duplicatas da 1.6.46/1.6.45.
- 147 OGGs preservados byte a byte.
- **190 testes aprovados, 0 falhas**; 70 JS/MJS, 37 JSON e 147/147 referências de áudio.
- Testes Node usam mocks; Bedrock Android não foi executado nesta sessão.
- Malha 3D Void Meteor ainda não integrada.
