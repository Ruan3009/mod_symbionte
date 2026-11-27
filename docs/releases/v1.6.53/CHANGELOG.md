# Symbiote Spider 1.6.53 — Crash-safe Journal Recovery

- Marcador persistente `ss:core_restore_pending` antes de limpar/reaplicar propriedades ao recolocar o bloco.
- Bloco colocado antes de uma interrupção, mesmo sem ID, é reconhecido como restauração parcial por coordenada/snapshot.
- A lista identifica restaurações interrompidas e permite retry pelo mesmo snapshot.
- Núcleo com outro ID nunca é modificado.
- Falha em limpeza/gravação/propriedade/estágio/limite de armazenamento tenta rollback para ar; o snapshot permanece.
- Snapshots validados por whitelist de chaves/tipos, números finitos, limites e coerência de progresso/estágio/temporizador.
- Estados `sterile`, destruição por fogo, exposição letal, chaves/tipos desconhecidos e dados contraditórios são recusados.
- Runner serializado evita colisão dos mocks temporários compartilhados.
- **235 testes aprovados, zero falhas**; 72 JS/MJS, 38 JSON, 147/147 referências de áudio.
- Fase 2 concluída em nível de implementação; runtime Bedrock real pendente e não bloqueia fase 3.
