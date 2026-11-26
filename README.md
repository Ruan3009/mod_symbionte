# Symbiote Spider — Minecraft Bedrock

Projeto de addon para Minecraft Bedrock, independente do projeto Mark II.

## Versão atual
- **1.6.51 — Core Recovery, Load Budget & Void Meteor Model**
- Minecraft mínimo: **1.26.60**; APIs estáveis @minecraft/server 2.11.0 e @minecraft/server-ui 2.3.0.
- Testes Node.js: **223 aprovados, 0 falhas**.
- Verificação estrutural: **72 JavaScript/MJS, 38 JSON e 147/147 referências de áudio**.
- Fase 1: implementação de código concluída; validação Bedrock real pendente.
- Fase 2: recuperação redundante, limite de carga e geometria/texturas Void Meteor implementados; validação real pendente.

## Recuperação redundante
Cada núcleo mantém snapshot próprio com dimensão, coordenadas, estágio e propriedades biológicas. O item Controle Symbiote no Criativo permite **Recuperar núcleo perdido (48 blocos)**. A recuperação só ocorre na mesma dimensão e coordenada, com chunk carregado e espaço livre. O sistema não substitui blocos, não reinicia progresso/reserva e não repete nascimento já tentado. Snapshot e índice têm rollback conjunto se uma gravação falhar.

## Escalabilidade
- Limite de **256 núcleos por mundo**.
- Fila deduplicada por dimensão/coordenada.
- Até **16 núcleos processados por tick de jogo**, com nova consulta do bloco antes de processar.
- Diagnóstico mostra fila, total processado, maior lote e maior atraso.
- Teste automatizado com 40 núcleos confirma o orçamento; não mede FPS real no Android.

## Geometria Void Meteor
O bloco usa geometry.symbiote.meteor_core, formada por **oito cuboides grandes**, base plana e projeções irregulares; extensão 29×26×29 px. A mesma geometria é usada em todos os estágios. Sete atlas 128×128 alteram apenas a textura: as fissuras roxas e a luminosidade crescem conforme a incubação; sterile apaga o brilho. É uma reconstrução baseada nas três capturas enviadas, não a malha original extraída do Sketchfab.

## Preservação
Incubação ambiental, alimentação por fragmentos, investigação por clique/toque, Controle Symbiote, proteção contra mineração, fraquezas de fogo e som, reação embrionária e prevenção de nascimento duplicado continuam presentes.

## Documentação
- [Roteiro das nove fases](docs/PHASE_ROADMAP_PTBR.md)
- [Pesquisa dos quadrinhos](docs/COMICS_ADAPTATION_ROADMAP_PTBR.md)
- [Fase 2 — núcleo e incubação](docs/phases/phase-2-incubation.md)
- [Fase 5 — biologia e fraquezas](docs/phases/phase-5-biology.md)
- [Relatório de QA 1.6.51](docs/releases/v1.6.51/QA_REPORT.md)
- [Estado da fase 2 1.6.51](docs/releases/v1.6.51/PHASE_2_STATUS.md)

## Limitações
A recuperação requer Criativo, mesma dimensão, distância máxima de 48 blocos, chunk carregado e posição livre. Chunks descarregados ou posições ocupadas ficam pendentes. O limite de 256 e lote de 16/tick foram verificados com mocks, sem medição de FPS Android. A geometria foi validada estruturalmente, mas não renderizada no Minecraft nesta sessão. Testes Node não substituem teste real; Minecraft Bedrock Android 1.26.66.1 não foi executado.
