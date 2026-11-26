# Symbiote Spider — Minecraft Bedrock

Projeto de addon para Minecraft Bedrock, independente do projeto Mark II.

## Versão atual
- **1.6.52 — Selectable Core Recovery**
- Minecraft mínimo: **1.26.60**; APIs estáveis `@minecraft/server` 2.11.0 e `@minecraft/server-ui` 2.3.0.
- **227 testes Node aprovados, 0 falhas**.
- Verificação estrutural: 72 JavaScript/MJS, 38 JSON e 147/147 referências de áudio.
- Fase 1: implementação de código concluída; validação Bedrock real pendente.
- Fase 2: recuperação redundante com seleção, loteamento e modelo Void Meteor implementados; validação real pendente.

## Recuperação selecionável (1.6.52)
O Controle Symbiote no Criativo abre uma lista paginada de núcleos recuperáveis, em vez de restaurar automaticamente apenas o mais próximo. Cada opção mostra perfil, estágio, progresso, reserva nutritiva, distância e coordenadas. O jogador escolhe um ID específico.

Antes de restaurar, o sistema relê o snapshot e revalida dados, dimensão, limite de 48 blocos, chunk carregado e posição livre. Se a posição tiver mudado desde a abertura do menu, a operação é recusada; nenhum bloco é sobrescrito. O progresso, temporizador e reserva são preservados. Páginas exibem sete candidatos por vez.

## Sistemas preservados da fase 2
- Snapshots individuais e rollback transacional do índice/diário.
- Limite de 256 núcleos por mundo e orçamento de até 16 por tick, com fila deduplicada.
- Geometria Void Meteor de oito cuboides grandes, base plana e texturas progressivas de fissuras roxas.
- Incubação ambiental, alimentação por fragmentos, reação embrionária a fogo/som, ruptura e prevenção de nascimento duplicado.

## QA e limites
A suíte Node passou com 227/227; o patch foi aplicado a uma cópia limpa da 1.6.51 e reproduziu exatamente os 681 arquivos da 1.6.52 (20 adicionados, 11 modificados, zero removidos). Os 147 áudios OGG foram preservados byte a byte. Testes usam mocks: Minecraft Bedrock Android 1.26.66.1 não foi executado. Renderização, colisão, persistência real, multiplayer e FPS ainda exigem validação no jogo.

## Documentação
- [Roteiro das nove fases](docs/PHASE_ROADMAP_PTBR.md)
- [Pesquisa dos quadrinhos](docs/COMICS_ADAPTATION_ROADMAP_PTBR.md)
- [Fase 2 — núcleo e incubação](docs/phases/phase-2-incubation.md)
- [Fase 5 — biologia e fraquezas](docs/phases/phase-5-biology.md)
- [Relatório QA 1.6.52](docs/releases/v1.6.52/QA_REPORT.md)
- [Estado da fase 2 1.6.52](docs/releases/v1.6.52/PHASE_2_STATUS.md)

Os binários e o ZIP-fonte estão sendo fornecidos como artefatos desta conversa. A conexão GitHub disponível atualiza documentos, mas não oferece upload de assets binários de Release.
