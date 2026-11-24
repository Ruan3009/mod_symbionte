# Symbiote Spider — roteiro das nove fases

As fases são a ordem de evolução e integração. Alguns sistemas já existem parcialmente; a ideia é aprofundar e conectar, não apagar tudo e recomeçar.

## 1. Meteoro, chegada e impacto
**Objetivo:** chegada convincente, segura e diferente por ambiente.
**Melhorias:** perfil real do bioma; queda e efeitos visuais; impacto em terra, árvores, encostas e água; cratera irregular; fragmentos; proteção de construções; revalidação do local; geração em lotes; persistência e recuperação.
**Já feito:** 1.6.29–1.6.34 evoluíram biomas, água, crateras, proteção, limites de leitura, agendamento e validação fail-closed. A 1.6.34 exige centro completo antes de liberar simbiontes.
**Estado:** em andamento; teste real no Bedrock Android pendente.

## 2. Núcleo do meteoro e incubação
**Objetivo:** o impacto não libera todas as gosmas imediatamente.
**Melhorias:** fragmento intacto, núcleo exposto, núcleo ativo, incubação e liberação; progresso persistente; tempo/ambiente; reações a terreno, temperatura e água; pausa segura em chunks descarregados; recuperação ao reabrir mundo; prevenção de núcleos duplicados.
**Estado:** não iniciada; o fluxo atual ainda libera ss:symbiote ao concluir o impacto.

## 3. Nascimento e fase livre da gosma
**Objetivo:** forma livre é a gosma rasteira/autônoma, não Venom humanoide.
**Melhorias:** despertar, deslocamento rasteiro, exploração, esconderijo, fuga, curiosidade, aproximação contextual, maturidade, repouso e busca; identidade separada de ss:venom.
**Estado:** parcialmente implementada; falta conectar à incubação e ampliar robustez.

## 4. Inteligência, personalidade e memória
**Objetivo:** cada simbionte é um indivíduo com decisões e lembranças próprias.
**Melhorias:** prioridades contextuais, ameaças/oportunidades, traços individuais, memória de experiências e hospedeiros, confiança/conflito, diálogo sem repetição excessiva e decisão influenciada por fome/medo/energia/vínculo.
**Estado:** parcialmente implementada em mind/, voice/, personality e relationships; falta aprofundar simulação, persistência e integração.

## 5. Biologia, alimentação, energia e fraquezas
**Objetivo:** necessidades físicas afetam decisões e sobrevivência.
**Melhorias:** fome, energia, descanso, exposição, recuperação, maturidade, alimentos, prioridades quando debilitado, deterioração por exposição prolongada ao fogo e fraqueza sonora (sinos/Warden), com som repelindo/forçando separação, não matando.
**Estado:** sistemas de alimentação/energia/descanso/exposição parciais em survival/; fraquezas precisam formalização e testes.

## 6. Busca, avaliação e compatibilidade do hospedeiro
**Objetivo:** não escolher apenas a criatura mais próxima.
**Melhorias:** jogadores, aldeões, animais e mobs suportados; avaliação de espécie, saúde, força, resistência, tamanho, comportamento, compatibilidade, preferências, perigo, oportunidade e tentativas anteriores. Hospedeiro mais forte aumenta potencial com limites.
**Estado:** parcialmente implementada em biology/, host_registry e survival/lifecycle.js; falta ampliar cobertura e validar combinações.

## 7. União, rejeição e disputa de controle
**Objetivo:** vínculo biológico e psicológico entre duas vontades.
**Melhorias:** contato, tentativa, união, estabilização, compatibilidade, esforço fisiológico, rejeição, disputa de controle, manipulação, controle involuntário e separação forçada.
**Estado:** parcialmente implementada; falta integrar incubação/maturidade e testes longos.

## 8. Manifestação no hospedeiro e habilidades
**Objetivo:** manifestação vinculada ao hospedeiro sem Venom independente andando pelo mundo.
**Melhorias:** forma interna/manifestada, aparência/animações, habilidades/itens/cooldowns, combate contextual, fraquezas e separação visual correta; IA da gosma não é transferida ao Venom humanoide.
**Estado:** parcialmente implementada; faltam testes e ligação com evolução do hospedeiro.

## 9. Relação de longo prazo, evolução e ciclo completo
**Objetivo:** vínculo com consequências e memória durante várias sessões.
**Melhorias:** evolução individual, relação conforme tratamento, histórico de hospedeiros, separação/reencontro/reconhecimento, persistência ao descarregar/recarregar, recuperação de dados corrompidos, migração, prevenção de duplicatas e ciclo completo.
**Estado:** parcialmente implementada em identidade, instâncias, memória, relacionamento e reidratação; falta teste longo e integração final.

## Regra de avanço
Uma fase só termina após testes unitários, simulações normais e extremas, integração, persistência/migração, preservação de recursos e documentação. Quando possível, também teste real no Bedrock Android. Simulação Node nunca será descrita como teste real do jogo.
