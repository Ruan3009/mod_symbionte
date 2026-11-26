# Symbiote Spider — roteiro das nove fases

Este roteiro combina o estado real do código com o planejamento criativo. A pesquisa de quadrinhos separa fatos publicados, recepção pública/crítica e adaptações para o addon; nada sugerido vira automaticamente cânone.

## 1. Meteoro, chegada e impacto
**Implementado:** perfis de bioma/terreno, cratera adaptativa, inspeção do local, proteção de construções, registro de impacto, retomada idempotente e criação do núcleo.

**Inspiração:** origem extraterrestre em `Secret Wars` #8 e saga do uniforme negro; `Venom` (2018) `Rex` para uma mitologia antiga por trás da espécie.

**Propostas:** assinatura biológica persistente do impacto; sinais locais de que o meteoro está vivo; resíduos e reações ambientais sutis; pistas antigas sem transformar Knull em chefe inicial. O meteoro é uma premissa do addon, não a origem clássica do simbionte nos quadrinhos.

**Estado:** implementação de código concluída; teste no Bedrock real pendente.

## 2. Núcleo do meteoro e incubação
**Objetivo:** o meteoro deixa um núcleo persistente que amadurece em etapas e só libera a gosma livre no fim da ruptura.

**Base persistente (1.6.43–1.6.44):** entidades antigas `ss:meteor_core` continuam compatíveis; novos impactos usam `ss:meteor_core_block`, com propriedades por bloco, índice mundial, tick nativo e proteção contra pistões.

**Ambiente e nascimento (1.6.45):** bioma, água e fontes reconhecidas de calor alteram a taxa; luz é registrada, mas não altera o progresso. Estágios `sealed → awakening → active → ready → rupturing → released`; ruptura de cerca de três segundos; brilho máximo 7 e proteção contra duplicatas.

**Alimentação e interação (1.6.46–1.6.49):** cada `ss:meteor_fragment` soma 8 pontos de reserva, até 40, transferida para energia inicial da gosma (`min(100, 65 + reserva)`). O fragmento não acelera a incubação. Clique/toque investiga ou alimenta; Controle Symbiote no Criativo solicita reconciliação restrita e transacional.

**Fogo e som no embrião (1.6.50):** chama ativa adjacente soma 22 de exposição/s; aos 100, o núcleo vira `sterile` permanentemente. Lava, magma e temperatura isolada não contam como chama. Sino manual soma 14; Sonic Boom que atinge uma entidade próxima soma 40. A perturbação decai 0,35/s e, a partir de 28, pausa incubação e ruptura; abaixo do limite retoma o ciclo. Som não mata o embrião nem provoca nascimento prematuro.

**Recuperação redundante (1.6.51):** cada núcleo possui snapshot persistente com posição, dimensão, estágio e dados biológicos. Snapshot e índice são gravados transacionalmente com rollback. O Controle Symbiote recupera um núcleo removido por explosão/edição externa na mesma dimensão, até 48 blocos, se a posição original estiver carregada e livre. Não sobrescreve blocos, não reinicia progresso/reserva e não ressuscita núcleos estéreis. Se a liberação já foi tentada, confirma o descendente por token/tag e nunca cria outro.

**Recuperação selecionável (1.6.52):** o Controle Symbiote apresenta uma lista paginada de núcleos recuperáveis, mostrando espécie, estágio, progresso, reserva, distância e coordenadas. O jogador seleciona um ID, em vez de depender apenas do núcleo mais próximo. A operação relê snapshot e posição no momento da escolha; se o chunk descarregar, a posição for ocupada ou os dados mudarem, não sobrescreve nenhum bloco. A lista é ordenada por distância, sete candidatos por página, e o raio é limitado a 48 blocos mesmo se um chamador pedir mais.

**Carga e desempenho (1.6.51):** máximo de 256 núcleos por mundo; fila por dimensão/coordenada com deduplicação; até 16 núcleos processados por tick de jogo. O processador busca novamente o bloco pela coordenada para evitar referências obsoletas. Um teste automatizado com 40 núcleos confirma o limite por tick, mas não mede FPS real.

**Visual Void Meteor (1.6.51):** geometria `geometry.symbiote.meteor_core`, formada por oito cuboides grandes, base plana e projeções irregulares; extensão 29×26×29 px. A mesma malha permanece em todos os estágios. Sete atlas 128×128 alteram apenas a textura: rachaduras roxas e brilho aumentam com a maturação; `sterile` apaga o brilho. É uma reconstrução baseada nas três capturas enviadas, não a malha original do Sketchfab.

**Estado:** interação, incubação, alimentação, recuperação redundante/selecionável, escalonamento e geometria estão implementados e cobertos por testes automatizados na 1.6.52 (227 testes). Faltam testes de reinício, chunk unload/reload, multiplayer, desempenho real e validação da renderização/colisão no Bedrock Android. A fase 2 ainda não está validada no jogo real.

## 3. Nascimento e fase livre da gosma
**Implementado:** `ss:symbiote` livre, movimento rasteiro e base de autonomia; `ss:venom` é forma ligada/manifestada, não o ser que nasce do núcleo.

**Inspiração:** Klyntar como seres sencientes e empáticos, não só trajes; objetivo próprio do Venom em `Lethal Protector`.

**Propostas:** explorar antes de escolher hospedeiro; curiosidade, medo, fome, repouso e proteção como prioridades concorrentes; reconhecimento do jogador que cuidou do núcleo, sem vínculo automático; buscar abrigo quando debilitado.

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
