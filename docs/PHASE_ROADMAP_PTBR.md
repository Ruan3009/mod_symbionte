# Symbiote Spider — roteiro das nove fases

As fases organizam a evolução funcional e criativa do addon. Não são apenas etapas de programação: incluem IA, biologia, aparência, diálogos, vocabulário, direção vocal, áudio, conteúdo e integração.

## 1. Meteoro, chegada e impacto
**Objetivo:** fazer a chegada do simbionte começar com um evento convincente, adaptado ao ambiente e seguro para o mundo.

**Implementação concluída até 1.6.42:** perfis de bioma e terreno; crateras adaptativas; inspeção de água, árvores e encostas; proteção persistente de construções; geração em lotes; diário de impacto; retomada idempotente por coluna; bloqueio seguro em falhas; payload por entrada; tags de recuperação; confirmação de identidade, estado e espécie visual da gosma. Os impactos cancelam quando a segurança da área não pode ser confirmada.

**Testes automatizados:** os módulos de terreno, proteção, recuperação, payload e migração são cobertos por testes Node com mocks da Script API. A bateria base da 1.6.42 tinha 151 testes aprovados. A validação do motor Bedrock (chunks, reinício real, renderização, efeitos, áudio e desempenho Android) continua pendente.

**Pendência externa, não bloqueadora da programação:** teste in-game no Bedrock 1.26.66.1. Esses ensaios exigem o próprio Minecraft e um dispositivo capaz de executá-lo; não serão tratados como impedimento para desenvolver as fases seguintes. A trava persistente por saturação da proteção de construções permanece como salvaguarda conservadora: quando o limite é atingido, novos meteoros são bloqueados em vez de descartar proteção antiga. Um procedimento de manutenção/auditoria para reverter essa trava pode ser desenvolvido separadamente.

**Estado:** implementação da fase 1 concluída para fins de avanço do projeto; validação de runtime documentada como pendente externa.

## 2. Núcleo do meteoro e incubação
**Objetivo:** o meteoro deixa um núcleo persistente que amadurece em etapas e só então libera a gosma livre.

**Base persistente (1.6.43–1.6.44):** entidades-núcleo antigas `ss:meteor_core` continuam compatíveis, mas novos impactos usam `ss:meteor_core_block`, com propriedades individuais, índice mundial, tick nativo a cada 20 ticks e interação por clique/toque. Espécie, estado, progresso e intenção de nascimento ficam guardados no bloco; armazenamento é limitado a 1 KB e o bloco não é movido por pistões.

**Ambiente dinâmico (1.6.45):** a cada tick, o núcleo consulta o bioma atual e verifica água líquida e fontes ativas de calor nos seis blocos adjacentes. Água aplica fator 0,65; calor próximo aplica 1,12. O modificador de bioma continua ativo e a taxa final fica limitada entre 0,35 e 1,5. A luz é registrada para análise, mas não modifica o ritmo. O progresso pausa quando o chunk não está carregado.

**Visual e nascimento (1.6.45):** a mesma forma cúbica é mantida, com fissuras e brilho crescentes por textura/estágio. Ao atingir 100%, passa por `ready` e `rupturing`; cerca de três segundos depois, libera `ss:symbiote`. A liberação continua protegida contra duplicatas. O brilho máximo é 7 para não alterar regras de surgimento de mobs hostis.

**Limite conhecido:** ainda usa `minecraft:geometry.full_block` e textura 16×16. A malha 3D da referência externa não foi importada. O nível de luz é registrado, não usado como variável de incubação; fontes de calor são apenas blocos adjacentes reconhecidos, não uma simulação térmica completa.

**Ainda falta:** alimentação/estímulos, reação a dano e exposição a fogo/som, recuperação de núcleos órfãos/incertos, limite de núcleos por mundo, testes com muitos núcleos, reinício/multiplayer e validação in-game da persistência, dos efeitos e do desempenho Android.

**Estado:** em andamento; a 1.6.45 aprofunda ambiente e ruptura, mas não declara a fase 2 concluída.

## 3. Nascimento e fase livre da gosma
**Objetivo:** garantir que a forma livre seja a gosma rasteira/autônoma, não Venom humanoide.

**O que será melhorado:** despertar; deslocamento no chão; exploração; esconderijo; fuga; curiosidade; aproximação contextual; maturidade; repouso, observação, investigação e busca. A identidade da gosma permanece separada da entidade humanoide `ss:venom`.

**Estado:** parcialmente implementada. Já existe entidade livre, estados e busca autônoma; a fase 2 conectará o nascimento ao núcleo incubado.

## 4. Inteligência, personalidade, vocabulário e voz
**Objetivo:** cada simbionte deve parecer um indivíduo com decisões coerentes, lembranças próprias e uma identidade verbal reconhecível.

**O que será melhorado:** prioridades contextuais; percepção de ameaças e oportunidades; personalidade individual; memória de experiências e hospedeiros; confiança/conflito; diálogos menos repetitivos; decisões influenciadas por fome, medo, energia e vínculo. A subetapa 4A — Vocabulário, diálogo e identidade vocal — trata explicitamente da escrita das falas, vocabulário, personalidade verbal, reconhecimento de intenção, direção vocal, áudio, legendas e revisão dentro do Bedrock.

**Estado:** parcialmente implementada em `mind/`, `voice/`, `personality` e `relationships`. A base atual contém 147 falas sintetizadas em pt-BR, roteamento mental/externo e legendas; vocabulário e qualidade vocal ainda precisam de revisão. [Plano detalhado da etapa 4A](docs/phases/phase-4-language-voice.md).

## 5. Biologia, alimentação, energia e fraquezas
**Objetivo:** necessidades físicas afetam decisões e sobrevivência, em vez de serem números decorativos.

**O que será melhorado:** fome, energia, descanso, exposição, recuperação e maturidade; tipos de alimento; prioridades quando debilitado; deterioração por exposição prolongada ao fogo; fraqueza a estímulos sonoros, incluindo sinos e ataque sônico do Warden. Som deve repelir/forçar afastamento ou separação, não matar por si só.

**Estado:** alimentação, energia, descanso e exposição já existem parcialmente em `survival/`; fraquezas de fogo e som precisam ser formalizadas, testadas e conectadas ao ciclo.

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

**O que será melhorado:** apresentação vinculada ao hospedeiro; alternância entre forma interna/manifestada; aparência e animações; habilidades e itens; cooldowns; combate contextual; efeitos das fraquezas; separação/retorno visual. A IA da gosma livre não deve ser transferida ao Venom humanoide.

**Estado:** parcialmente implementada. Itens de habilidade, modelo/animações e apresentação do vínculo já existem; falta ampliar testes e conectar à evolução do hospedeiro.

## 9. Relação de longo prazo, evolução e ciclo completo
**Objetivo:** o vínculo continua tendo consequências e memória ao longo de muitas sessões.

**O que será melhorado:** evolução individual; relação que muda conforme tratamento; histórico de hospedeiros; separação e reencontro; reconhecimento do antigo hospedeiro; identidade/estado ao descarregar e recarregar entidades; recuperação de dados corrompidos; migração de versões; prevenção de duplicatas; fechar o ciclo entre núcleo, gosma livre, hospedeiro, separação e retorno.

**Estado:** parcialmente implementada em identidade persistente, instâncias, memória, relacionamento e reidratação de vínculo; precisa de testes longos e integração final.

---

## Regra de avanço
Uma fase pode avançar quando a implementação e os testes automatizados disponíveis cobrem seu objetivo e os riscos externos estão claramente documentados. Teste no Bedrock real é obrigatório antes de declarar runtime validado ou considerar o addon pronto para uso público, mas não bloqueia o desenvolvimento da próxima fase quando o dispositivo de teste não está disponível. Simulação Node nunca será descrita como teste real do jogo.
