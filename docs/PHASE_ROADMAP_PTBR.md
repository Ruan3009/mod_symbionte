# Symbiote Spider — roteiro das nove fases

As fases representam a ordem de evolução e integração. Alguns sistemas das fases seguintes já existem parcialmente; a ideia é aprofundá-los e conectá-los, não apagar tudo e recomeçar.

## 1. Meteoro, chegada e impacto
**Objetivo:** fazer a chegada do simbionte começar com um evento convincente, seguro e diferente por ambiente.

**O que será melhorado:** perfil real do bioma; queda e efeitos visuais; impacto em terreno seco, árvores, encostas e água; cratera irregular; fragmentos; proteção de construções; revalidação do local; geração em lotes; persistência; diagnóstico e recuperação de falhas.

**Já avançou:** 1.6.29–1.6.35 aprimoraram perfis ambientais, crateras, água, árvores, leitura limitada de blocos, agendamento por lotes e simulações integradas. A 1.6.36 removeu o descarte silencioso de marcas antigas: ao exceder 1.000 colunas ou 30.000 caracteres, grava uma trava global persistente e cancela todos os meteoros em vez de esquecer construções. JSON corrompido também deixa a proteção em estado fail-closed. A 1.6.39 endureceu a conclusão: qualquer coluna periférica incerta ou escavação incompleta bloqueia a liberação de fragmentos e simbiontes; árvores naturais reconhecidas continuam sendo exclusões seguras.

**Testes atuais:** 133 testes Node aprovados; 66 arquivos JS/MJS e 33 JSONs verificados; 147/147 referências de áudio válidas. O módulo real de meteoros é simulado com Script API falsa, incluindo falhas de armazenamento, agenda, leitura e escavação. Isso não substitui execução no motor Bedrock.

**Pendência específica:** a 1.6.39 impede a liberação do conteúdo quando há colunas periféricas incertas ou incompletas, mas ainda não retoma automaticamente um impacto interrompido por descarregamento/reinicialização. Esse caminho precisa de um desenho persistente próprio antes de ser implementado, para evitar duplicar escavações ou entidades.

**Estado:** em andamento. A validação real no Bedrock Android 1.26.66.1 continua pendente. A trava global de saturação é intencional e exige manutenção/auditoria explícita para ser removida.

## 2. Núcleo do meteoro e incubação
**Objetivo:** o impacto não libera todas as gosmas imediatamente. O fragmento/núcleo passa por estágios antes de liberar um organismo.

**O que será melhorado:** fragmento intacto, núcleo exposto, núcleo ativo, incubação e liberação; progresso persistente; tempo e condições ambientais; reação ao terreno, temperatura e água; pausa segura em áreas descarregadas; recuperação após fechar/reabrir o mundo; prevenção de núcleos duplicados.

**Estado:** não iniciada. Hoje a conclusão do impacto ainda libera entidades `ss:symbiote`; esta fase mudará esse fluxo para uma incubação persistente.

## 3. Nascimento e fase livre da gosma
**Objetivo:** garantir que a forma livre seja a gosma rasteira/autônoma, não Venom humanoide.

**O que será melhorado:** despertar; deslocamento no chão; exploração; esconderijo; fuga; curiosidade; aproximação contextual; maturidade; repouso, observação, investigação e busca. A identidade da gosma permanece separada da entidade humanoide `ss:venom`.

**Estado:** parcialmente implementada. Já existe entidade livre, estados e busca autônoma; falta conectar com a incubação e ampliar robustez.

## 4. Inteligência, personalidade e memória
**Objetivo:** cada simbionte deve parecer um indivíduo com decisões coerentes e lembranças próprias.

**O que será melhorado:** prioridades contextuais; percepção de ameaças e oportunidades; personalidade individual; memória de experiências e hospedeiros; confiança/conflito; diálogos menos repetitivos; decisões influenciadas por fome, medo, energia e vínculo.

**Estado:** parcialmente implementada em `mind/`, `voice/`, `personality` e `relationships`; precisa de mais simulações, persistência e integração com a fase livre.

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
Uma fase só é considerada concluída depois de testes unitários; simulações normais e extremas; testes de integração entre módulos; verificação de persistência/migração; revisão de recursos preservados; documentação das limitações. Quando possível, também teste dentro do Bedrock Android. Simulação Node não será descrita como teste real do jogo.
