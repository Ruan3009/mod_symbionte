# Symbiote Spider — roteiro das nove fases

As fases organizam a evolução funcional e criativa do addon. Não são apenas etapas de programação: incluem IA, biologia, aparência, diálogos, vocabulário, direção vocal, áudio, conteúdo e integração.

[Detalhes da fase 1](phases/phase-1-meteors.md) · [Detalhes da fase 2](phases/phase-2-incubation.md) · [Vocabulário e voz (4A)](phases/phase-4-language-voice.md)

## 1. Meteoro, chegada e impacto
**Objetivo:** fazer a chegada do simbionte começar com um evento convincente, seguro e diferente por ambiente.

**O que será melhorado:** perfil real do bioma; queda e efeitos visuais; impacto em terreno seco, árvores, encostas e água; cratera irregular; fragmentos; proteção de construções; revalidação do local; geração em lotes; persistência; diagnóstico e recuperação de falhas.

**Já avançou:** 1.6.29–1.6.35 aprimoraram perfis ambientais, crateras, água, árvores, leitura limitada de blocos e agendamento por lotes. A 1.6.36 implementou uma trava persistente global quando a capacidade de marcas de construção se esgota, em vez de descartar proteções antigas. A 1.6.39 passou a impedir a liberação de fragmentos/simbiontes quando qualquer coluna periférica está incerta ou incompleta; árvores naturais reconhecidas continuam sendo exclusões seguras. A 1.6.40 adicionou um diário persistente por impacto: grava intenções antes de alterar cada coluna, confere os blocos após a escrita, retoma tarefas pendentes, reconhece alterações já aplicadas e não sobrescreve blocos modificados durante a pausa. A 1.6.41 dividiu a liberação final em entradas independentes por fragmento/simbionte, salvou cada tentativa antes do spawn e passou a reconhecer entidades marcadas após falhas de checkpoint; resultados não confirmáveis ficam como incertos e não são repetidos. A 1.6.42 alinhou `ss:state` com a propriedade de componente usada pela IA, validou o índice visual antes da tag de recuperação e migra estados dinâmicos legados de mundos 1.6.41.

**Testes atuais:** 151 testes Node aprovados; 68 arquivos JS/MJS e 33 JSONs verificados; 147/147 referências de áudio. O módulo real de meteoros é exercitado com Script API simulada, incluindo falhas de armazenamento, scheduler, indisponibilidade de coluna, escrita parcial, conflito de bloco, migração de estado, inicialização de entidade e mapeamento exclusivo dos 32 seletores visuais. Isso não substitui execução no motor Bedrock.

**Pendências específicas:** testar no Bedrock real o descarregamento/recarregamento de chunks, reinício do mundo/script, persistência das propriedades dinâmicas, retorno do scheduler e desempenho Android. O estágio de liberação agora é at-most-once por entrada: spawns confirmados por tag são reconhecidos, entradas pendentes continuam, e entradas sem confirmação viram `uncertain` sem repetição automática. Ainda existe uma janela entre criar a entidade e aplicar/serializar a tag; um fechamento nessa janela pode deixar uma entrada incerta ou ausente.

**Pendência externa, não bloqueadora da programação:** teste in-game no Bedrock 1.26.66.1. Esses ensaios exigem o próprio Minecraft e um dispositivo capaz de executá-lo; não serão tratados como impedimento para desenvolver as fases seguintes. A trava persistente por saturação da proteção de construções permanece como salvaguarda conservadora: quando o limite é atingido, novos meteoros são bloqueados em vez de descartar proteção antiga. Um procedimento de manutenção/auditoria para reverter essa trava pode ser desenvolvido separadamente.

**Estado:** implementação da fase 1 concluída para fins de avanço do projeto; validação de runtime documentada como pendente externa.

## 2. Núcleo do meteoro e incubação
**Objetivo:** o impacto não libera todas as gosmas imediatamente. O fragmento/núcleo passa por estágios antes de liberar um organismo.

**O que será melhorado:** fragmento intacto, núcleo exposto, núcleo ativo, incubação e liberação; progresso persistente; tempo e condições ambientais; reação ao terreno, temperatura e água; pausa segura em áreas descarregadas; recuperação após fechar/reabrir o mundo; prevenção de núcleos duplicados.

**Implementado inicialmente na 1.6.43:** novos impactos geram `ss:meteor_core` no lugar de criar imediatamente as gosmas. O núcleo mantém espécie, estado previsto, bioma, progresso e intenção de liberação em propriedades persistentes. A sequência começa selada, passa por despertar e atividade metabólica, e chega a pronta. O tempo-base é 6.000 ticks (cerca de cinco minutos de tempo de jogo a 20 ticks por segundo); o bioma ajusta a velocidade. O progresso só avança enquanto a entidade está carregada e sendo processada, então descarregar a região pausa a incubação em vez de conceder progresso offline. A liberação é at-most-once: uma tag exclusiva permite reconhecer o simbionte já criado; resultado incerto não gera uma segunda gosma. O comando de investigação informa perfil, estágio, progresso e estado previsto.

**Ainda falta nesta fase:** aprofundar condições ambientais reais (luz, temperatura, água e exposição), interação do jogador com o núcleo, reações e sinais visuais/sonoros por estágio, regras de falha/interrupção, manutenção de núcleos órfãos, limites de quantidade por mundo e integração completa com a fase livre. A aparência atual usa provisoriamente a geometria compactada da gosma existente; a identidade visual definitiva poderá ser refinada quando os modelos de referência estiverem disponíveis.

**Testes da 1.6.43:** 167 testes Node aprovados, 70 arquivos JS/MJS, 35 JSONs e 147/147 caminhos de áudio; patch reproduzido sobre a fonte limpa 1.6.42, com 559 arquivos comparados e zero diferenças. Testes no motor Bedrock permanecem pendentes.

**Estado:** em andamento. A 1.6.43 é a primeira implementação funcional do ciclo persistente, não a conclusão da fase.

## 3. Nascimento e fase livre da gosma
**Objetivo:** garantir que a forma livre seja a gosma rasteira/autônoma, não Venom humanoide.

**O que será melhorado:** despertar; deslocamento no chão; exploração; esconderijo; fuga; curiosidade; aproximação contextual; maturidade; repouso, observação, investigação e busca. A identidade da gosma permanece separada da entidade humanoide `ss:venom`.

**Estado:** parcialmente implementada. Já existe entidade livre, estados e busca autônoma; falta conectar com a incubação e ampliar robustez.

## 4. Inteligência, personalidade, vocabulário e voz
**Objetivo:** cada simbionte deve parecer um indivíduo com decisões coerentes e lembranças próprias.

**O que será melhorado:** prioridades contextuais; percepção de ameaças e oportunidades; personalidade individual; memória de experiências e hospedeiros; confiança/conflito; diálogos menos repetitivos; decisões influenciadas por fome, medo, energia e vínculo. A subetapa 4A — Vocabulário, diálogo e identidade vocal — trata explicitamente da escrita das falas, vocabulário, personalidade verbal, reconhecimento de intenção, direção vocal, áudio, legendas e revisão dentro do Bedrock.

**Estado:** parcialmente implementada em `mind/`, `voice/`, `personality` e `relationships`; precisa de mais simulações, persistência e integração com a fase livre. A base de voz já contém 147 falas sintetizadas em pt-BR e roteamento de áudio mental/externo, mas a revisão de vocabulário e qualidade vocal ainda está pendente. [Plano detalhado da etapa 4A](phases/phase-4-language-voice.md).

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
