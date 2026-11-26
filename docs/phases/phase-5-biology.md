# Fase 5 — Biologia, alimentação, energia e fraquezas

Status: **fraquezas do simbionte vivo implementadas na 1.6.48; reação do núcleo embrionário ligada na 1.6.50; fase continua em andamento**.

## Fogo — letal, acumulativo e permanente
- Causas confirmadas para o organismo vivo: fire, fireTick, campfire e soulCampfire.
- Exposição ativa acumula 22 pontos/s e a gosma recebe 2,5 pontos adicionais de dano/s.
- Aos 100 pontos, o indivíduo é desintegrado permanentemente e o vínculo é encerrado.
- Sem chama, exposição cai 1,5 ponto/s. Lava, magma, temperatura e explosão genérica isolada não ativam a regra.
- No embrião (1.6.50), fogo ativo adjacente soma 22 pontos/s; aos 100, estágio sterile terminal e sem nascimento. Quando a chama cessa, exposição cai 1,5/s.
- A letalidade permanente é uma regra de design aprovada para o addon, não uma lei invariável de todas as histórias.

## Som — desorientação e expulsão
- Sino tocado manualmente até 16 blocos: +14.
- Sonic Boom confirmado do Warden: +40.
- A partir de 28, autonomia e controle involuntário ficam suspensos; a partir de 65, desorientação severa; a 100, o simbionte vivo é expulso.
- Após expulsão, mantém 55 pontos e recupera 1,5 ponto/s; vinculado, recupera 0,35 ponto/s. Som não causa dano de saúde direto.
- No embrião, a perturbação pausa incubação e ruptura em 28; decai 0,35/s e retoma abaixo do limite. Não mata o embrião nem antecipa nascimento.
- Limitações: sino manual é detectado; redstone/projétil ainda não. Sonic Boom é reconhecido quando atinge uma entidade.
