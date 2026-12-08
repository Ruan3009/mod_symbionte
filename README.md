# Symbiote Spider — Minecraft Bedrock

Projeto de addon para Minecraft Bedrock, independente do projeto Mark II.

## Estado atual do projeto

- **Versão mais recente informada pelo mantenedor: 1.6.93**
- **Fase atual: Fase 4 — diálogos, personalidade e integração de voz do simbionte**
- Plataforma-alvo de teste: Minecraft Bedrock Android.
- A versão 1.6.93 é a referência de desenvolvimento. Os downloads das versões 1.6.91, 1.6.92 e 1.6.93 estão apresentando erro de recuperação; por isso, o pacote-fonte mais recente ainda precisa ser recuperado para continuar a integração com segurança.
- Não usar uma versão antiga como substituta da 1.6.93 sem autorização: isso pode perder recursos e correções posteriores.

## Fase 4 — personalidade e voz

A direção vocal aprovada para Venom é uma voz de criatura alienígena grave, espessa, áspera e orgânica, mas com ritmo vivo, sarcasmo e carisma. A interpretação deve variar conforme a situação sem parecer uma leitura robótica nem ficar excessivamente lenta.

A biblioteca de interpretação está sendo desenvolvida com estes tons:

- Conversa neutra e curiosidade desconfiada
- Sarcasmo e provocação divertida
- Ameaça controlada
- Raiva breve e explosiva
- Proteção possessiva do hospedeiro
- Sinceridade rara
- Humor absurdo e risadas monstruosas

As novas frases elaboradas para esses tons ainda **não estão confirmadas como integradas ao addon**. A integração depende da recuperação do pacote-fonte correto da 1.6.93.

A voz personalizada escolhida está salva no serviço de criação de voz. Novas gravações podem consumir créditos; portanto, o projeto não deve depender de geração paga de áudio. Enquanto não houver novos arquivos de áudio disponíveis, as frases podem ser preparadas como conteúdo textual e organizadas para reutilizar sons existentes compatíveis.

## Última base de QA documentada

A última validação detalhada registrada neste README é da versão **1.6.55**. Ela é um registro histórico de testes, não uma declaração de que a 1.6.93 passou pelos mesmos testes.

### QA 1.6.55 — registro histórico

- `npm test`: **265 aprovados, 0 falhas**, em três execuções consecutivas.
- `npm run check`: **76 JS/MJS, 38 JSON e 147/147 referências de áudio**.
- Fonte base 1.6.54: 698 arquivos; fonte final: 707; patch: 22 caminhos (9 novos, 13 modificados, zero removidos).
- Overlay reconstruído numa cópia limpa: 707 arquivos idênticos, sem ausências, extras ou diferenças.
- 147 OGGs preservados byte a byte; packs e hashes conferidos.

## Fase 3 — controle e predação (1.6.55, histórico)

O addon mantém três dimensões independentes: compatibilidade biológica, vontade/resistência e utilidade física do corpo. Alterar a vontade não altera compatibilidade; utilidade física muda a preferência e o tipo de movimento, não a compatibilidade.

Animais passivos (vaca, porco, ovelha, galinha e coelho) têm vontade muito baixa e são normalmente dominados. Villagers e monstros comuns contestam mais. Iron golem e Warden são alvos de resistência de elite. Ender Dragon e Wither estavam bloqueados para uma fase futura. O controle avançado do jogador permanece separado.

Quando dominado, um hospedeiro NPC pode ser usado para procurar presas terrestres/aquáticas, mover o corpo com steering limitado e atacar usando a entidade hospedeira. Carne/peixe derrubados podem ser consumidos pelo ciclo biológico. Se não houver presa e a fome ficar extrema, hospedeiros orgânicos podem ser parasitados gradualmente; o crédito de alimento só ocorre quando o dano ao hospedeiro é confirmado. Hospedeiros não orgânicos podem ser usados fisicamente, mas não consumidos.

Personalidade estratégica/manipuladora conserva um corpo útil e prefere caçar; predatória busca alimento; protetora/leal preserva o vínculo; impulsiva/egoísta aceita sacrificar o hospedeiro mais cedo. Familiaridade corporal é memória própria do addon por tipo de hospedeiro.

## Limites e testes

- A QA documentada acima corresponde à 1.6.55.
- Minecraft Bedrock Android 1.26.66.1 é o alvo de teste informado, mas não há confirmação de teste de jogo da versão 1.6.93 neste README.
- Testes Node e mocks não comprovam física, pathfinding, animações, multiplayer, persistência do engine ou FPS.
- A API não expõe as memórias internas privadas da IA vanilla; `hostKnowledge` é memória própria do addon.
- Não declarar novos recursos, áudios ou correções como implementados até serem integrados e verificados na versão-fonte atual.

## Documentação

- [Roteiro das nove fases](docs/PHASE_ROADMAP_PTBR.md)
- [Pesquisa dos quadrinhos](docs/COMICS_ADAPTATION_ROADMAP_PTBR.md)
- [Fase 2 — núcleo e incubação](docs/phases/phase-2-incubation.md)
- [Fase 3 — gosma livre e hospedeiros](docs/phases/phase-3-free-symbiote.md)
- [Fase 5 — biologia e fraquezas](docs/phases/phase-5-biology.md)
- [Release 1.6.55 — changelog histórico](docs/releases/v1.6.55/CHANGELOG.md)
- [Release 1.6.55 — QA histórico](docs/releases/v1.6.55/QA_REPORT.md)
- [Release 1.6.55 — status histórico da fase 3](docs/releases/v1.6.55/PHASE_3_STATUS.md)

## Distribuição e recuperação

Os downloads das versões 1.6.91, 1.6.92 e 1.6.93 foram reportados com erro pelo mantenedor. Até a recuperação e verificação do pacote-fonte mais recente, este repositório não deve ser tratado como espelho garantido dos binários atuais.

A conexão GitHub usada para atualizar este README permite editar documentação, mas não faz upload de assets binários de Release.