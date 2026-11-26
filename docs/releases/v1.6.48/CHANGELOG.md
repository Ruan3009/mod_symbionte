# Symbiote Spider 1.6.48 — Flame Lethality & Sonic Expulsion

## Fogo: fraqueza letal acumulativa
- Dano confirmado de chama `fire`, `fireTick`, `campfire` e `soulCampfire` marca exposição.
- Em cada segundo de exposição ativa, a gosma acumula 22 pontos e sofre 2,5 pontos adicionais de dano.
- Aos 100 pontos, o indivíduo é desintegrado permanentemente e seu vínculo é encerrado.
- Sem fogo, exposição cai 1,5 ponto por segundo.
- Lava, magma, temperatura e explosões genéricas isoladas não ativam a regra.

## Som: desorientação e expulsão
- Sino tocado manualmente até 16 blocos: +14.
- Sonic Boom do Warden confirmado: +40.
- A partir de 28, autonomia e controle involuntário ficam suspensos; 65 é desorientação severa.
- Aos 100, o simbionte é expulso vivo, com 55 pontos residuais para recuperação.
- Recuperação: 0,35/s enquanto vinculado e 1,5/s livre. Som não causa dano de saúde por si só.
- Sino acionado por redstone/projétil ainda não está detectado.

## Preservação
- Dados de fogo/som são persistidos e migrados para instâncias antigas com valor zero.
- Núcleo, alimentação, incubação, ruptura, proteção de mineração e recuperação do índice foram preservados.
- 147 OGGs preservados byte a byte.

## QA
- 198 testes automatizados aprovados, 0 falhas.
- 72 JS/MJS, 37 JSON, 147/147 referências de áudio.
- Testes Node usam mocks; Bedrock Android não foi executado nesta sessão.
- Fase 5 continua em desenvolvimento; geometria 3D Void Meteor pendente.
