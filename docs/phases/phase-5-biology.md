# Fase 5 — Biologia, alimentação, energia e fraquezas

Status: **fraquezas do simbionte vivo implementadas na 1.6.48; reação do núcleo embrionário integrada na 1.6.50. Fase em andamento.**

## Fogo — letal, acumulativo e permanente
- Causas confirmadas para o organismo vivo: `fire`, `fireTick`, `campfire` e `soulCampfire`.
- Exposição ativa acumula 22 pontos/s e a gosma recebe 2,5 pontos adicionais de dano/s.
- Aos 100 pontos, o indivíduo é desintegrado permanentemente e o vínculo é encerrado.
- Sem chama, exposição cai 1,5 ponto/s. Lava, magma, temperatura e explosão genérica isolada não ativam a regra.
- No núcleo embrionário (1.6.50), fogo ativo adjacente soma 22 pontos/s; aos 100, o estágio vira `sterile` e não existe nascimento nem recuperação administrativa daquele indivíduo. Sem chama, a exposição do núcleo se recupera 1,5 ponto/s.
- A letalidade permanente é uma regra de design aprovada para o addon, não uma lei invariável de todas as histórias.

## Som — desorientação e expulsão
- Sino tocado manualmente até 16 blocos: +14.
- Sonic Boom confirmado do Warden: +40.
- A partir de 28, autonomia e controle involuntário ficam suspensos; a partir de 65, desorientação severa; a 100, o simbionte vivo é expulso.
- Após expulsão, mantém 55 pontos e recupera 1,5 ponto/s; vinculado, recupera 0,35 ponto/s. Som não causa dano de saúde direto.
- No núcleo embrionário (1.6.50), a perturbação pausa incubação e contagem de ruptura a partir de 28; decai 0,35 ponto/s e retoma o ciclo abaixo do limite. Não mata o embrião nem antecipa nascimento.
- Limitações: sino manual detectado; redstone/projétil ainda não. Sonic Boom é reconhecido quando atinge uma entidade.

## Próximas melhorias
Feedback visual/sonoro progressivo, comportamento de fuga do fogo, sino por redstone/projétil, resistência adaptativa limitada, telemetria e testes reais de tempo, vínculo, chunks e multiplayer. A lógica do núcleo está coberta por mocks, mas precisa validação dentro do Bedrock.
