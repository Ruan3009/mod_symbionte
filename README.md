# Symbiote Spider — Minecraft Bedrock

Projeto de addon para Minecraft Bedrock, independente do projeto Mark II.

## Versão atual
- **1.6.53 — Crash-safe Journal Recovery**
- Minecraft mínimo: **1.26.60**; APIs estáveis \`@minecraft/server\` 2.11.0 e \`@minecraft/server-ui\` 2.3.0.
- **235 testes Node aprovados, 0 falhas**.
- Verificação estrutural: 72 JavaScript/MJS, 38 JSON e 147/147 referências de áudio.
- Fase 1: implementação de código concluída; validação Bedrock real pendente.
- Fase 2: implementação concluída em código; validação real continua pendente e não bloqueia a fase 3.

## Recuperação de núcleo após interrupção
A recuperação selecionável da 1.6.52 agora tolera interrupções depois de recolocar o bloco e antes de restaurar todas as propriedades. O marcador persistente \`ss:core_restore_pending\` identifica a operação parcial e permite retry pelo snapshot original. Falhas de escrita tentam reverter o bloco para ar, mantendo o snapshot disponível. Um núcleo de ID diferente nunca é sobrescrito.

Snapshots são validados por whitelist de chaves/tipos, números finitos, limites e coerência entre progresso, estágio e temporizador. Estados terminais por fogo e dados contraditórios são recusados. Nascimentos já tentados continuam sem spawn duplicado.

## Sistemas da fase 2
- Núcleo persistente, incubação ambiental, ruptura e nascimento protegido por token.
- Alimentação por \`ss:meteor_fragment\`, reserva persistente e energia inicial limitada a 100.
- Reação embrionária a fogo (esterilização terminal) e som (pausa sem matar).
- Recuperação redundante e selecionável, rollback transacional e retry após interrupção.
- Máximo de 256 núcleos por mundo e até 16 processados por tick.
- Geometria Void Meteor de oito cuboides grandes, base plana e texturas progressivas de rachaduras roxas.

## QA
\`npm test\`: **235 aprovados, 0 falhas**. \`npm run check\`: 72 JS/MJS, 38 JSON e 147/147 referências de áudio. A suíte cobre reinicialização simulada da instância, chunk unload/reload, interrupção antes/depois do marcador, rollback, retry, snapshots terminais/corrompidos e proteção contra sobrescrita.

O patch da 1.6.52 foi aplicado a uma cópia limpa: 688 arquivos reproduzidos, zero ausentes, extras ou diferenças. 147 OGGs preservados byte a byte.

## Limite de validação
Os testes Node usam mocks e não comprovam renderização, colisão, persistência do engine, UI real, multiplayer ou FPS. Minecraft Bedrock Android 1.26.66.1 não foi executado nesta sessão. A validação no jogo fica pendente para quando o dispositivo estiver disponível; ela não bloqueia o início da fase 3.

## Documentação
- [Roteiro das nove fases](docs/PHASE_ROADMAP_PTBR.md)
- [Pesquisa dos quadrinhos](docs/COMICS_ADAPTATION_ROADMAP_PTBR.md)
- [Fase 2 — núcleo e incubação](docs/phases/phase-2-incubation.md)
- [Fase 5 — biologia e fraquezas](docs/phases/phase-5-biology.md)
- [Release 1.6.53 — changelog](docs/releases/v1.6.53/CHANGELOG.md)
- [Release 1.6.53 — QA](docs/releases/v1.6.53/QA_REPORT.md)
- [Release 1.6.53 — status da fase 2](docs/releases/v1.6.53/PHASE_2_STATUS.md)

Os pacotes e o ZIP-fonte completo estão anexados como artefatos desta conversa. A conexão atual do GitHub atualiza documentação, mas não oferece upload de assets binários de Release.
