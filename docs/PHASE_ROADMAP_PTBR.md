# Symbiote Spider — roteiro das nove fases

Este roteiro combina o estado real do código com o planejamento criativo. A pesquisa de quadrinhos separa fatos publicados, recepção pública/crítica e adaptações para o addon; nada sugerido vira automaticamente cânone.

## 1. Meteoro, chegada e impacto
**Implementado:** perfis de bioma/terreno, cratera adaptativa, inspeção do local, proteção de construções, registro de impacto, retomada idempotente e criação do núcleo.

**Inspiração:** origem extraterrestre em `Secret Wars` #8 e saga do uniforme negro; `Venom` (2018) `Rex` para uma mitologia antiga por trás da espécie.

**Propostas:** assinatura biológica persistente do impacto; sinais locais de que o meteoro está vivo; resíduos e reações ambientais sutis; pistas antigas sem transformar Knull em chefe inicial. O meteoro é uma premissa do addon, não a origem clássica do simbionte nos quadrinhos.

**Estado:** implementação de código concluída; teste no Bedrock real pendente.

## 2. Núcleo do meteoro e incubação
**Implementado:** bloco persistente, incubação ambiental, alimentação por fragmentos, reação embrionária a fogo/som, ruptura, recuperação redundante e selecionável, retry após interrupção, scheduler de carga e geometria Void Meteor.

**Proteção de recuperação (1.6.51–1.6.53):** snapshots individuais por ID/dimensão/coordenada; lista paginada e escolha explícita; raio de 48 blocos; restaura apenas com chunk carregado e posição livre. O marcador \`ss:core_restore_pending\` permite retomar restauração interrompida. Falhas de escrita tentam rollback para ar e preservam o snapshot. Snapshots passam por whitelist de chaves/tipos, limites e validação de coerência biológica; estados terminais ou contraditórios são recusados.

**Carga e visual:** máximo de 256 núcleos, deduplicação por coordenada e 16 processamentos por tick. O Void Meteor é reconstruído com oito cuboides grandes, base plana e sete atlas de fissuras roxas progressivas.

**Estado:** implementação de código concluída na 1.6.53, com 235 testes automatizados aprovados. Só resta validação no Bedrock real (renderização, colisão, persistência, multiplayer e desempenho Android). Essa pendência externa não bloqueia a fase 3.

## 3. Nascimento, autonomia e uso de hospedeiros
**Implementado:** `ss:symbiote` é a gosma livre e autônoma; `ss:venom` é forma ligada/humanoide. Na 1.6.54, a gosma ganhou exploração curta, busca por alimento, abrigo e evasão de hostis.

**Controle e predação (1.6.55):** compatibilidade, vontade e utilidade física do corpo são sistemas separados. Animais passivos têm vontade baixa; villagers/monstros comuns contestam; iron golem e Warden têm resistência de elite; Ender Dragon/Wither bloqueados. Jogadores continuam no sistema avançado independente. Hospedeiros dominados podem usar seus próprios movimentos/ataques para caçar presas terrestres e aquáticas; a carne caída é consumida pelo ciclo biológico. Sem presa e com fome extrema, um hospedeiro orgânico pode ser parasitado até morrer; dano recusado não concede alimento. Personalidade altera preservação, caça e limiar de sacrifício. `hostKnowledge` persiste familiaridade por classe de corpo.

**Ainda falta:** curiosidade e investigação contextual; escolha alimento/abrigo/hospedeiro em situações concorrentes; navegação complexa; animar ataques por espécie; habilidades especiais corporais; memória espacial e personalidade influenciando exploração.

**Estado:** fase 3 em andamento. 265 testes automatizados aprovados na 1.6.55; física/pathfinding/animação reais pendentes de Bedrock.

## 4. Inteligência, personalidade, memória e voz
**Implementado:** camadas de decisão, memória, relações, personalidade e voz; 147 falas sintetizadas em pt-BR.

**Inspiração:** dualidade de Eddie e simbionte, vínculo/histórico de `Absolute Carnage`, legado e identidade na fase de Al Ewing/Ram V.

**Propostas:** voz individual por perfil; memória episódica que afete decisões; vocabulário que mude gradualmente; reconhecer quem alimentou, ameaçou, protegeu ou rejeitou; comunicação não verbal para estados importantes; reduzir falas repetidas sem estado que as justifique.

## 5. Biologia, alimentação, energia e fraquezas
**Implementado:** fome, energia, descanso e exposição; reserva nutritiva do núcleo; fogo letal acumulativo e som como desorientação/expulsão no organismo vivo; reação embrionária a fogo e som.

**Inspiração:** fogo/calor e vibrações sônicas são fraquezas em várias histórias, mas a intensidade varia entre indivíduos e continuidades. Na fase do traje negro, ruído intenso desestabiliza o vínculo e pode permitir a separação.

**Fogo no organismo vivo (1.6.48):** dano confirmado de chama acumula exposição e dano até a desintegração permanente; lava, magma e temperatura isolados não contam. **Som:** sinos acrescentam perturbação, o Sonic Boom do Warden pesa mais e, no limite, expulsa o simbionte vivo sem matá-lo.

**Reação do embrião (1.6.50):** chama ativa adjacente acumula exposição até esterilizar permanentemente o núcleo; som pausa incubação e ruptura enquanto a perturbação fica acima do limiar, sem matar o embrião.

**Regra de design:** a letalidade permanente do fogo é uma escolha para o addon, aprovada pelo usuário, não uma lei invariável de todas as histórias.
## 6. Busca, avaliação e compatibilidade do hospedeiro
**Implementado até 1.6.54:** registro de hospedeiros, cálculo inicial de compatibilidade, força e preferências.

**Integração 1.6.55:** compatibilidade biológica é independente de vontade e utilidade física. A vontade é configurada por classe e individualmente; animais passivos são quase sempre dominados, villagers/monstros comuns resistem mais, iron golem/Warden são elite e bosses permanecem bloqueados. Utilidade do corpo (mobilidade, força, durabilidade, sentidos, ataque, caça e modo de movimento) altera a escolha sem alterar compatibilidade. Familiaridade por tipo de hospedeiro é persistida em `hostKnowledge`.

**Próximas propostas:** ampliar combinações, contextualizar saúde/estabilidade/ameaça, memória de rejeições e testes in-game de classes variadas.


## 7. União, rejeição e disputa de controle
**Implementado:** cálculo de compatibilidade, registro de tentativas, controle involuntário contextual; 1.6.55 adiciona resolução de vontade/resistência NPC sem substituir o sistema avançado do jogador.

**Inspiração:** influência gradual do traje sobre Peter; aliança Eddie-simbionte em `Amazing Spider-Man` #300; separação e ambivalência em `Separation Anxiety`.

**Implementação NPC 1.6.55:** animais passivos são dominados rapidamente; villagers e monstros comuns contestam; iron golem/Warden exigem pressão e traits mais fortes. Ender Dragon/Wither são recusados na entrada e no vínculo. Players continuam com disputa de controle própria e mais elaborada.

**Próximas propostas:** integração mais profunda com ciclo de rejeição e separação, influência prolongada, consequências de tentativa falha, e depois habilidades corporais específicas.


## 8. Manifestação no hospedeiro e habilidades
**Implementado:** `ss:venom` como apresentação vinculada, com modelo, animações, itens, habilidades e cooldowns.

**Inspiração:** `Lethal Protector` para proteção física; Agent Venom para uso tático; `King in Black` para possibilidades avançadas de escala e manifestação.

**Propostas:** manifestação parcial (braços, olhos, mandíbula, escudo/placas/filamentos); habilidades com custo energético; conjunto variável conforme perfil e estabilidade do vínculo; formas cósmicas somente para evolução avançada. Nenhum Venom humanoide independente nasce do núcleo.

## 9. Relação longa, evolução e ciclo completo
**Implementado:** memória de relacionamento, histórico e identidade persistente em desenvolvimento.

**Inspiração:** codices e rastros de antigos hospedeiros em `Absolute Carnage`; hive-mind em `King in Black`; herança e identidade em `Venom` (2021–24).

**Propostas:** memória resumida de hospedeiros; evolução baseada em experiências; reconhecer antigos hospedeiros; herança de traços sem clones; rastros raros de memória coletiva, sem omniscência global; ciclo núcleo → gosma → hospedeiro → separação → evolução/descendência.

## Seleção de histórias e recepção
Notas do ComicBookRoundUp consultadas em 26/11/2026: `Venom` (2018) 8,2 críticos/8,5 leitores (300/1.825 avaliações); `Absolute Carnage` 7,7/7,9 (67/322); `King in Black` 7,9/8,0 (68/328); `Venom` (2021) 7,7/8,4 (147/1.168); `Venom` (2011) 7,8/7,6 (216/145); `Lethal Protector` 8,4 leitores (48; sem nota crítica na página). Agregadores são indícios com viés e amostras diferentes, não uma verdade absoluta.

## Ordem de implementação
1. Fechar persistência/recuperação da fase 2.
2. Completar autonomia e comportamento contextual da fase 3.
3. Refinar memória, decisão e voz da fase 4.
4. Conectar fome/fogo/som à sobrevivência e aos vínculos na fase 5.
5. Ampliar busca e compatibilidade das fases 6–7 em conjunto.
6. Refinar manifestação e habilidades da fase 8.
7. Concluir linhagem, memória e ciclo longo na fase 9.

## Fontes principais
- Marvel, Peter Parker in comics: https://www.marvel.com/characters/spider-man-peter-parker/in-comics
- Marvel, Eddie Brock reading list / ASM #300: https://share.marvel.com/comics/discover/713/venom-eddie-brock
- Marvel, Klyntar and symbiotes: https://www.marvel.com/articles/comics/a-complete-guide-to-marvel-s-galactic-empires
- Marvel, Flash Thompson / Agent Venom: https://www.marvel.com/characters/flash-thompson
- Marvel, Separation Anxiety #1: https://www.marvel.com/comics/issue/62594/venom_separation_anxiety_1994_1
- ComicBookRoundUp, Venom 2018: https://comicbookroundup.com/comic-books/reviews/marvel-comics/venom-%282018%29
- ComicBookRoundUp, Absolute Carnage: https://comicbookroundup.com/comic-books/reviews/marvel-comics/absolute-carnage-%282019%29
- ComicBookRoundUp, King in Black: https://comicbookroundup.com/comic-books/reviews/marvel-comics/king-in-black
- ComicBookRoundUp, Venom 2021: https://comicbookroundup.com/comic-books/reviews/marvel-comics/venom-%282021%29
- ComicBookRoundUp, Venom 2011: https://comicbookroundup.com/comic-books/reviews/marvel-comics/venom-%282011%29
- ComicBookRoundUp, Lethal Protector: https://cbru-hreqbehxhzgbatfm.eastus-01.azurewebsites.net/comic-books/reviews/marvel-comics/venom-lethal-protector-%281993%29

As nove fases cobrem o estado atual e as propostas sem copiar páginas, falas ou roteiros protegidos. Testes simulados não serão descritos como validação in-game.
