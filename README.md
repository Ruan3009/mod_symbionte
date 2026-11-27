# Symbiote Spider — Minecraft Bedrock

Projeto de addon para Minecraft Bedrock, independente do projeto Mark II.

## Versão atual
- **1.6.54 — Free Goo Roaming & Scavenging**
- Minecraft mínimo: **1.26.60**; APIs estáveis \`@minecraft/server\` 2.11.0 e \`@minecraft/server-ui\` 2.3.0.
- **246 testes Node aprovados, 0 falhas**.
- Verificação estrutural: **74 JavaScript/MJS, 38 JSON e 147/147 referências de áudio**.
- Fase 1: implementação de código concluída; validação Bedrock real pendente.
- Fase 2: implementação concluída na 1.6.53; somente ensaios dentro do Bedrock real continuam pendentes e não bloqueiam a fase 3.
- Fase 3: iniciada; a gosma livre agora explora, procura alimento e evita ameaças quando não tem alvo de hospedeiro.

## Fase 3 — autonomia da gosma livre (1.6.54)
\`ss:symbiote\` não fica imóvel quando não encontra hospedeiro: seleciona destinos curtos em superfícies verificadas, procura comida caída quando fome/energia exigem, procura afastar-se de fogo/perigos e evade criaturas hostis. Energia muito baixa pausa exploração não urgente. O som acima do limiar interrompe a locomoção.

A percepção de comida/ameaças ocorre a cada 20 ticks; impulsos curtos são aplicados a cada 5 ticks. O movimento não avança fome, energia, idade ou memória. O objetivo do deslocamento fica em propriedades dinâmicas; o ciclo de exploração é persistido no registro biológico.

\`ss:venom\` permanece como forma humanoide/vinculada. Não é o organismo livre e não procura hospedeiros.

## Fase 2 — implementação concluída na 1.6.53
Núcleo persistente, incubação ambiental, alimentação por fragmentos, fraquezas embrionárias, ruptura, recuperação redundante/selecionável, restauração após interrupção, orçamento de processamento e geometria Void Meteor estão implementados. Restam testes reais de renderização, colisão, persistência no motor, multiplayer e desempenho Android; não bloqueiam a fase 3.

## QA da 1.6.54
- \`npm test\`: **246 aprovados, 0 falhas**.
- \`npm run check\`: **74 JavaScript/MJS, 38 JSON e 147/147 referências de áudio**.
- Testes cobrem prioridades de exploração/comida/abrigo/evasão/repouso, direção determinística, impulso limitado, validação de coordenadas e cooldowns.
- Node usa mocks; não substitui o teste de física/pathfinding dentro do Minecraft.

## Documentação
- [Roteiro das nove fases](docs/PHASE_ROADMAP_PTBR.md)
- [Pesquisa dos quadrinhos](docs/COMICS_ADAPTATION_ROADMAP_PTBR.md)
- [Fase 2 — núcleo e incubação](docs/phases/phase-2-incubation.md)
- [Fase 3 — gosma livre](docs/phases/phase-3-free-symbiote.md)
- [Fase 5 — biologia e fraquezas](docs/phases/phase-5-biology.md)
- [Release 1.6.54 — changelog](docs/releases/v1.6.54/CHANGELOG.md)
- [Release 1.6.54 — QA](docs/releases/v1.6.54/QA_REPORT.md)
- [Release 1.6.54 — status da fase 2](docs/releases/v1.6.54/PHASE_2_STATUS.md)
- [Release 1.6.54 — status da fase 3](docs/releases/v1.6.54/PHASE_3_STATUS.md)

## Limite de validação
Minecraft Bedrock Android 1.26.66.1 não foi executado. Os testes automatizados não comprovam renderização, física, colisão, pathfinding real, UI, persistência do engine, multiplayer ou FPS. A fase 2 aguarda apenas essa validação externa; o desenvolvimento da fase 3 continua.

Os binários e o ZIP-fonte estão disponíveis como artefatos desta conversa. A conexão atual do GitHub atualiza documentação, mas não oferece upload de assets binários de Release.
