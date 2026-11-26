# Symbiote Spider — roteiro das nove fases

As fases organizam a evolução funcional e criativa do addon. Não são apenas etapas de programação: incluem IA, biologia, aparência, diálogos, vocabulário, direção vocal, áudio, conteúdo e integração.

## 1. Meteoro, chegada e impacto
**Objetivo:** fazer a chegada do simbionte começar com um evento convincente, adaptado ao ambiente e seguro para o mundo.

**Implementação concluída até 1.6.42:** perfis de bioma e terreno; crateras adaptativas; inspeção de água, árvores e encostas; proteção persistente de construções; geração em lotes; diário de impacto; retomada idempotente por coluna; bloqueio seguro em falhas; payload por entrada; tags de recuperação; confirmação de identidade, estado e espécie visual da gosma. Os impactos cancelam quando a segurança da área não pode ser confirmada.

**Pendência externa, não bloqueadora da programação:** teste in-game no Bedrock 1.26.66.1. Esses ensaios exigem o próprio Minecraft e um dispositivo capaz de executá-lo. A trava persistente por saturação da proteção de construções continua conservadora: quando o limite é atingido, novos meteoros são bloqueados em vez de descartar proteção antiga.

**Estado:** implementação da fase 1 concluída para fins de avanço do projeto; validação de runtime documentada como pendente externa.

## 2. Núcleo do meteoro e incubação
**Objetivo:** o meteoro não libera a gosma imediatamente. Ele deixa um núcleo persistente que passa por etapas, amadurece e só então libera um simbionte.

**Base persistente (1.6.43–1.6.44):** entidades-núcleo antigas `ss:meteor_core` continuam compatíveis, mas novos impactos usam o bloco `ss:meteor_core_block`, com propriedades por bloco, índice mundial de coordenadas, tick nativo a cada 20 ticks e investigação por clique/toque. O núcleo mantém espécie, estado previsto, progresso, identidade do impacto e dados da incubação. O armazenamento por bloco é conferido contra o limite de 1 KB; o bloco é imóvel para pistões.

**Ambiente dinâmico (1.6.45):** a cada tick nativo, o núcleo consulta o bioma atual e verifica água e fontes de calor ativas nos seis blocos adjacentes. Água próxima aplica fator 0,65; fonte de calor próxima aplica fator 1,12. O modificador do bioma continua ativo, e o fator final é limitado entre 0,35 e 1,5. O nível de luz é registrado e mostrado ao investigar, mas não altera o progresso nesta versão. A taxa é recalculada enquanto o chunk está carregado; descarregar o chunk pausa o ciclo.

**Visual e nascimento (1.6.45):** a mesma geometria de bloco é mantida; as texturas progressivas deixam as fissuras mais evidentes e o brilho do núcleo aumenta por estágio. Ao atingir 100%, passa por `ready` e `rupturing`; a sequência leva cerca de três segundos até a liberação. A gosma `ss:symbiote` só aparece no final, após a confirmação persistente, mantendo a proteção contra duplicatas. O brilho máximo foi limitado a 7 para evitar interferir com o limiar de iluminação usado pelo jogo para surgimento de mobs hostis.

**Investigação e alimentação direta (1.6.46):** botão direito no PC ou toque no celular chama `onPlayerInteract`. Com a mão vazia ou outro item, a mensagem mostra espécie prevista, estado biológico, etapa, progresso, bioma, água/calor próximos, luminosidade, ritmo, reserva nutritiva e energia de nascimento prevista. Segurando `ss:meteor_fragment`, o jogador pode alimentar o núcleo durante a incubação: cada fragmento acrescenta 8 pontos, até 40. A gosma recebe 65 + reserva de energia inicial, limitada a 100. São necessários no máximo cinco fragmentos. O alimento não acelera o progresso nem reduz a ruptura; não é aceito depois de `ready`. A reserva é persistida e o consumo do inventário é confirmado antes de considerar a operação concluída.

**Limite conhecido:** o núcleo ainda é um bloco cúbico `minecraft:geometry.full_block` com textura 16×16; a referência compartilhada não foi importada como malha 3D. O formato visual mais detalhado continua sendo uma tarefa separada. O nível de luz é registrado, mas temperatura ambiente, exposição solar e condições de iluminação ainda não são variáveis biológicas.

**Ainda falta nesta fase:** estímulos biológicos adicionais além dos fragmentos, reação à destruição/interrupção, recuperação e manutenção de núcleos órfãos/incertos, limites de núcleos por mundo, testes de muitos núcleos simultâneos e validação in-game de persistência, efeitos e desempenho Android. A integração com a fase livre também precisa ser exercitada em mundo real.

**Estado:** em andamento; a 1.6.46 acrescenta alimentação biológica persistente ao núcleo. A fase 2 ainda não está concluída.

## 3. Nascimento e fase livre da gosma
**Objetivo:** garantir que a forma livre seja a gosma rasteira/autônoma, não Venom humanoide.

**O que será melhorado:** despertar; deslocamento no chão; exploração; esconderijo; fuga; curiosidade; aproximação contextual; maturidade; repouso, observação, investigação e busca. A identidade da gosma permanece separada da entidade humanoide `ss:venom`.

**Estado:** parcialmente implementada. Já existe entidade livre, estados e busca autônoma; a fase 2 conecta o nascimento ao núcleo incubado.

## 4. Inteligência, personalidade, vocabulário e voz
**Objetivo:** cada simbionte deve parecer um indivíduo com decisões coerentes, lembranças próprias e uma identidade verbal reconhecível.

**O que será melhorado:** prioridades contextuais; percepção de ameaças e oportunidades; personalidade individual; memória de experiências e hospedeiros; confiança/conflito; diálogos menos repetitivos; decisões influenciadas por fome, medo, energia e vínculo. A subetapa 4A trata escrita, vocabulário, personalidade verbal, reconhecimento de intenção, direção vocal, áudio, legendas e revisão no Bedrock.

**Estado:** parcialmente implementada em `mind/`, `voice/`, `personality` e `relationships`; base com 147 falas sintetizadas em pt-BR. Vocabulário e qualidade vocal ainda precisam de revisão.

## 5. Biologia, alimentação, energia e fraquezas
**Objetivo:** necessidades físicas afetam decisões e sobrevivência, em vez de serem números decorativos.

**O que será melhorado:** fome, energia, descanso, exposição, recuperação e maturidade; tipos de alimento; prioridades quando debilitado; deterioração por exposição prolongada ao fogo; fraqueza a estímulos sonoros, incluindo sinos e ataque sônico do Warden. Som deve repelir/forçar afastamento ou separação, não matar por si só.

**Estado:** alimentação, energia, descanso e exposição já existem parcialmente; fraquezas de fogo e som precisam ser formalizadas, testadas e conectadas ao ciclo.

## 6. Busca, avaliação e compatibilidade do hospedeiro
**Objetivo:** o simbionte não escolhe simplesmente a criatura mais próxima.

**O que será melhorado:** identificar jogadores, aldeões, animais e mobs suportados; avaliar espécie, saúde, força, resistência, tamanho, comportamento e compatibilidade; ponderar preferências; considerar perigo, oportunidade e tentativas anteriores; hospedeiro forte aumenta potencial do simbionte com limites e equilíbrio.

**Estado:** parcialmente implementada em `biology/`, `host_registry` e `survival/lifecycle.js`; precisa ampliar cobertura e validar combinações.

## 7. União, rejeição e disputa de controle
**Objetivo:** o vínculo deve ser uma relação biológica e psicológica entre duas vontades.

**O que será melhorado:** contato, tentativa, união e estabilização; compatibilidade alta/média/baixa; esforço fisiológico; risco de rejeição; disputa de controle; manipulação; controle involuntário contextual; separação forçada. Compatibilidade não significa obediência automática.

**Estado:** parcialmente implementada com cálculo de compatibilidade, registro de tentativas, disputa de controle e controle involuntário; precisa de integração com incubação/maturidade e testes longos.

## 8. Manifestação no hospedeiro e habilidades
**Objetivo:** a presença do simbionte se manifesta corretamente sem criar um Venom independente andando pelo mundo.

**O que será melhorado:** apresentação vinculada ao hospedeiro; alternância entre forma interna/manifestada; aparência e animações; habilidades e itens; cooldowns; combate contextual; efeitos das fraquezas; separação/retorno visual.

**Estado:** parcialmente implementada; itens, modelo/animações e apresentação do vínculo já existem, com ampliação de testes pendente.

## 9. Relação de longo prazo, evolução e ciclo completo
**Objetivo:** o vínculo continua tendo consequências e memória ao longo de muitas sessões.

**O que será melhorado:** evolução individual; relação que muda conforme tratamento; histórico de hospedeiros; separação e reencontro; reconhecimento do antigo hospedeiro; identidade/estado ao descarregar e recarregar entidades; recuperação de dados corrompidos; migração; prevenção de duplicatas; fechar o ciclo entre núcleo, gosma livre, hospedeiro, separação e retorno.

**Estado:** parcialmente implementada; precisa de testes longos e integração final.

---

## Regra de avanço
Uma fase pode avançar quando a implementação e os testes automatizados disponíveis cobrem seu objetivo e os riscos externos estão claramente documentados. Teste no Bedrock real é obrigatório antes de declarar runtime validado ou addon pronto para uso público, mas não bloqueia a programação seguinte quando o dispositivo de teste não está disponível. Simulação Node nunca será descrita como teste real do jogo.
