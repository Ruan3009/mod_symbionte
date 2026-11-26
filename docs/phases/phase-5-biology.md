# Fase 5 — Biologia, alimentação, energia e fraquezas

Status: **fraquezas iniciais implementadas na 1.6.48; fase continua em andamento**.

## Fogo — letal e acumulativo
- Causas confirmadas: `fire`, `fireTick`, `campfire` e `soulCampfire`.
- Exposição ativa acumula 22 pontos/s e a gosma sofre 2,5 pontos adicionais de dano/s.
- Aos 100 pontos, o indivíduo é desintegrado permanentemente e o vínculo é encerrado.
- Sem chama, exposição cai 1,5 ponto/s.
- Lava, magma, temperatura e explosão genérica isolada não ativam a regra.

## Som — desorientação e expulsão
- Sino tocado manualmente até 16 blocos: +14 pontos.
- Sonic Boom do Warden confirmado: +40 pontos.
- A partir de 28, autonomia/controle involuntário são suspensos; 65 = desorientação severa; 100 = expulsão viva.
- Após expulsão, o indivíduo conserva 55 pontos e recupera 1,5 ponto/s; vinculado, recupera 0,35 ponto/s.
- Som não causa dano de saúde direto.
- Limitação: sino manual detectado; redstone/projéteis ainda não.

## Interpretação dos quadrinhos
A vulnerabilidade sônica é clássica na história do traje negro: ruído intenso pode desestabilizar a ligação e permitir separação. Fogo/calor também aparece como fraqueza, mas a intensidade varia entre personagens e histórias. A letalidade permanente do fogo é uma regra de design específica deste addon, aprovada pelo usuário; não é tratada como lei invariável dos quadrinhos.

## Próximas melhorias
Feedback visual/sonoro progressivo, comportamento de fuga de chamas, sino por redstone/projétil, resistência aprendida limitada e testes reais de vínculo, fogo, Warden e multiplayer. A resposta do núcleo embrionário continua na fase 2.
