# Symbiote Spider — roteiro das nove fases

Este roteiro combina o estado real do código com o planejamento criativo. A pesquisa de quadrinhos separa fatos publicados, recepção pública/crítica e adaptações para o addon; nada sugerido vira automaticamente cânone.

## 1. Meteoro, chegada e impacto
**Implementado:** perfis de bioma/terreno, cratera adaptativa, inspeção do local, proteção de construções, registro de impacto, retomada idempotente e criação do núcleo.

**Inspiração:** origem extraterrestre em `Secret Wars` #8 e saga do uniforme negro; `Venom` (2018) `Rex` para uma mitologia antiga por trás da espécie.

**Propostas:** assinatura biológica persistente do impacto; sinais locais de que o meteoro está vivo; resíduos e reações ambientais sutis; pistas antigas sem transformar Knull em chefe inicial. O meteoro é uma premissa do addon, não a origem clássica do simbionte nos quadrinhos.

**Estado:** implementação de código concluída; teste no Bedrock real pendente.

## 2. Núcleo e incubação
**Implementado:** bloco persistente com dados por núcleo; incubação ambiental; fases visuais e ruptura; nascimento protegido contra duplicatas; alimentação por fragmentos; proteção contra mineração; autorrecuperação do índice e reconciliação administrativa restrita.

**Inspiração:** `Lethal Protector` / `Separation Anxiety` para descendência e separação; `Venom` (2018) #3–4 para história ancestral.

**Alimentação/interação (1.6.46–1.6.49):** cada `ss:meteor_fragment` acrescenta 8 pontos à reserva, até 40, transferidos como energia inicial da gosma (`min(100, 65 + reserva)`). Alimentar não acelera a maturação. Clique/toque direto investiga, alimenta ou solicita reconciliação administrativa; a 1.6.49 corrigiu o callback real. O Controle Symbiote do Criativo só repara falhas específicas do índice, preserva backup corrompido e nunca repete spawn incerto.

**Reação embrionária a fogo e som (1.6.50):** chama ativa adjacente soma 22 pontos de exposição por segundo; aos 100, o núcleo fica `sterile` permanentemente, escurece e nunca libera gosma. Sem chama, a exposição cai 1,5/s; lava, magma e temperatura isolados não contam. Sino manual soma 14; Sonic Boom do Warden que atinge entidade próxima soma 40. A perturbação decai 0,35/s e, a partir de 28, pausa incubação e ruptura; a partir de 65, é severa. Abaixo de 28 o ciclo retoma do progresso/temporizador salvo. Som não mata o embrião nem antecipa o nascimento.

**Limite visual:** geometria ainda é `minecraft:geometry.full_block` com texturas 16×16. A malha 3D Void Meteor não foi importada; `sterile` é apenas outro estágio da mesma geometria.

**Ainda falta:** diagnóstico/exportação avançada do backup; recuperação redundante caso o próprio bloco seja removido por explosão/edição externa; limites e telemetria para muitos núcleos; testes longos de reinício, chunk unload/reload, multiplayer e desempenho Android; importar o modelo Void Meteor; validação in-game.

**Estado:** em andamento. A 1.6.50 conecta estresse de chama e som ao embrião sem permitir morte por som ou nascimento prematuro. 218 testes Node passam; Bedrock real pendente.

## 3. Nascimento e fase livre da gosma
**Implementado:** `ss:symbiote` livre, movimento rasteiro e base de autonomia; `ss:venom` é forma ligada/manifestada, não o ser que nasce do núcleo.

**Inspiração:** Klyntar como seres sencientes e empáticos, não só trajes; objetivo próprio do Venom em `Lethal Protector`.

**Propostas:** explorar antes de escolher hospedeiro; curiosidade, medo, fome, repouso e proteção como prioridades concorrentes; reconhecimento do jogador que cuidou do núcleo, sem vínculo automático; buscar abrigo quando debilitado.

## 4. Inteligência, personalidade, memória e voz
**Implementado:** camadas de decisão, memória, relações, personalidade e voz; 147 falas sintetizadas em pt-BR.

**Inspiração:** dualidade de Eddie e simbionte, vínculo/histórico de `Absolute Carnage`, legado e identidade na fase de Al Ewing/Ram V.

**Propostas:** voz individual por perfil; memória episódica que afete decisões; vocabulário que mude gradualmente; reconhecer quem alimentou, ameaçou, protegeu ou rejeitou; comunicação não verbal para estados importantes; reduzir falas repetidas sem estado que as justifique.

## 5. Biologia, alimentação, energia e fraquezas
**Implementado:** fome, energia, descanso e exposição; reserva nutritiva do núcleo; fogo letal acumulativo e som como desorientação/expulsão no simbionte vivo.

**Inspiração:** fogo/calor e vibrações sônicas são fraquezas clássicas em várias histórias, mas a intensidade varia entre indivíduos e continuidades. Na fase do traje negro, ruído intenso desestabiliza o vínculo e permite a separação.

**Fogo no organismo vivo (1.6.48):** dano confirmado de chama acumula exposição e dano até a desintegração permanente; lava, magma e temperatura isolados não contam. **Som:** sinos acrescentam perturbação, o Sonic Boom do Warden pesa mais e, no limite, expulsa o simbionte vivo sem matá-lo.

**Reação do embrião (1.6.50):** chama ativa adjacente acumula exposição até esterilizar permanentemente o núcleo; som pausa incubação e ruptura enquanto a perturbação permanece acima do limiar, sem matar o embrião.

**Regra de design:** a letalidade permanente do fogo é uma escolha para o addon, aprovada pelo usuário, não uma lei invariável de todas as histórias.

## 6. Busca, avaliação e compatibilidade do hospedeiro
**Implementado:** registro de hospedeiros, cálculo inicial de compatibilidade, força e preferências.

**Inspiração:** Agent Venom/Flash como parceria disciplinada, além da ideia Marvel de vínculo empático Klyntar-hospedeiro.

**Propostas:** avaliar força e saúde separadas de compatibilidade; considerar espécie, comportamento, estabilidade e contexto; aprender com rejeições; permitir preferência por animais/mobs; explicar aproximação, hesitação ou recuo por sinais observáveis.

## 7. União, rejeição e disputa de controle
**Implementado:** cálculo de compatibilidade, registro de tentativas, conflito/controle involuntário contextual.

**Inspiração:** influência gradual do traje sobre Peter; aliança Eddie-simbionte em `Amazing Spider-Man` #300; separação e ambivalência em `Separation Anxiety`.

**Propostas:** contato → tentativa → adaptação → estabilização; duas vontades persistentes; influência gradual e resistência; compatibilidade reduz conflito mas não elimina divergência; separação guarda memória e pode afetar reencontro.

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
