# Symbiote Spider — Minecraft Bedrock

Projeto de addon para Minecraft Bedrock, independente do projeto Mark II.

## Versão atual
- **1.6.55 — Host Control, Predatory Use & Temporary Parasitism**
- Minecraft mínimo: **1.26.60**; APIs estáveis `@minecraft/server` 2.11.0 e `@minecraft/server-ui` 2.3.0.
- **265 testes Node aprovados, 0 falhas**; três execuções completas consecutivas.
- Verificação estrutural: **76 JavaScript/MJS, 38 JSON e 147/147 referências de áudio**.
- Fase 2: implementação concluída na 1.6.53; testes reais no Bedrock continuam pendentes e não bloqueiam a fase 3.
- Fase 3: em andamento; autonomia livre, controle de hospedeiros NPC, caça com corpo hospedeiro e parasitismo temporário.

## Fase 3 — controle e predação (1.6.55)
O addon mantém três dimensões independentes: compatibilidade biológica, vontade/resistência e utilidade física do corpo. Alterar a vontade não altera compatibilidade; utilidade física muda a preferência e o tipo de movimento, não a compatibilidade.

Animais passivos (vaca, porco, ovelha, galinha e coelho) têm vontade muito baixa e são normalmente dominados. Villagers e monstros comuns contestam mais. Iron golem e Warden são alvos de resistência de elite. Ender Dragon e Wither estão bloqueados para uma fase futura. O controle avançado do jogador permanece separado.

Quando dominado, um hospedeiro NPC pode ser usado para procurar presas terrestres/aquáticas, mover o corpo com steering limitado e atacar usando a entidade hospedeira. Carne/peixe derrubados podem ser consumidos pelo ciclo biológico. Se não houver presa e a fome ficar extrema, hospedeiros orgânicos podem ser parasitados gradualmente; o crédito de alimento só ocorre quando o dano ao hospedeiro é confirmado. Hospedeiros não orgânicos podem ser usados fisicamente, mas não consumidos.

Personalidade estratégica/manipuladora conserva um corpo útil e prefere caçar; predatória busca alimento; protetora/leal preserva o vínculo; impulsiva/egoísta aceita sacrificar o hospedeiro mais cedo. Familiaridade corporal é memória própria do addon por tipo de hospedeiro.

## QA 1.6.55
- `npm test`: **265 aprovados, 0 falhas**, em três execuções consecutivas.
- `npm run check`: **76 JS/MJS, 38 JSON, 147/147 referências de áudio**.
- Fonte base 1.6.54: 698 arquivos; fonte final: 707; patch: 22 caminhos (9 novos, 13 modificados, zero removidos).
- Overlay reconstruído numa cópia limpa: 707 arquivos idênticos, sem ausências/extras/diferenças.
- 147 OGGs preservados byte a byte; packs e hashes conferidos.

## Limites
Minecraft Bedrock Android 1.26.66.1 não foi executado. Node/mocks não comprovam física, pathfinding, animações de ataque, multiplayer, persistência do engine ou FPS. A API não expõe as memórias internas privadas da IA vanilla; `hostKnowledge` é memória própria do addon. Ender Dragon e Wither permanecem bloqueados.

## Documentação
- [Roteiro das nove fases](docs/PHASE_ROADMAP_PTBR.md)
- [Pesquisa dos quadrinhos](docs/COMICS_ADAPTATION_ROADMAP_PTBR.md)
- [Fase 2 — núcleo e incubação](docs/phases/phase-2-incubation.md)
- [Fase 3 — gosma livre e hospedeiros](docs/phases/phase-3-free-symbiote.md)
- [Fase 5 — biologia e fraquezas](docs/phases/phase-5-biology.md)
- [Release 1.6.55 — changelog](docs/releases/v1.6.55/CHANGELOG.md)
- [Release 1.6.55 — QA](docs/releases/v1.6.55/QA_REPORT.md)
- [Release 1.6.55 — status da fase 3](docs/releases/v1.6.55/PHASE_3_STATUS.md)

Os binários e o ZIP-fonte estão anexados como artefatos desta conversa. A conexão GitHub disponível atualiza documentação, mas não oferece upload de assets binários de Release.
