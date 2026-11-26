# Fase 5 — Biologia, alimentação, energia e fraquezas

Status: **primeiras fraquezas implementadas na 1.6.48; fase continua em andamento**.

## Base já existente
- Fome, energia, descanso, exposição e alimentação natural.
- Alimentação do hospedeiro e reserva nutritiva transferida do núcleo ao recém-nascido.
- Decisões e personalidade usam necessidades biológicas.

## Fogo — letal, acumulativo e permanente
- São aceitos sinais confirmados de dano de chama: `fire`, `fireTick`, `campfire` e `soulCampfire`.
- A cada segundo de exposição ativa, a instância soma 22 pontos de `fireExposure` e a gosma sofre 2,5 pontos adicionais de dano.
- Ao atingir 100 pontos, o simbionte é desintegrado permanentemente; o vínculo com o hospedeiro é limpo e não há renascimento automático desse indivíduo.
- Quando o fogo cessa, a exposição cai 1,5 ponto por segundo. Exposições separadas podem deixar sequelas e acumular novamente.
- Lava, magma, temperatura ambiente e explosão genérica não ativam a regra sozinhos. Uma explosão só conta se depois causar dano de chama real.
- Essa letalidade é uma regra de design do addon, definida pelo usuário e inspirada também nas representações audiovisuais citadas por ele. Não é apresentada como regra universal e invariável de todos os quadrinhos.

## Som — desorientação e expulsão, não morte
- Tocar manualmente um sino a até 16 blocos acrescenta 14 pontos de `sonicDisruption`.
- Um impacto confirmado do Sonic Boom do Warden acrescenta 40 pontos.
- Aos 28 pontos, autonomia da gosma e controle involuntário do hospedeiro ficam suspensos; a gosma livre também interrompe a perseguição.
- Aos 65 pontos, a desorientação é severa. Aos 100, o vínculo é rompido e o simbionte é expulso vivo.
- Após a expulsão, ele conserva 55 pontos e recupera 1,5 ponto/s. Enquanto vinculado, recupera 0,35 ponto/s.
- O som não aplica dano direto à saúde. O dano normal do Warden continua sendo o dano do jogo.
- Limitação: sino tocado manualmente é detectado; ativações por redstone e projéteis ainda não estão conectadas.

## Leitura dos quadrinhos e adaptação
- A vulnerabilidade sônica do traje negro é um elemento clássico: o som desestabiliza a ligação e pode permitir a separação.
- Fogo/calor também aparece como fraqueza recorrente, mas a intensidade varia entre personagens, histórias e fases de evolução.
- O jogo torna a consequência do fogo explícita e letal após exposição acumulada. Som, por outro lado, afeta sentidos e controle e pode forçar uma separação sem matar.
- O Sonic Boom do Warden é uma adaptação Minecraft de uma perturbação sônica intensa, não um elemento dos quadrinhos.

## Próximas melhorias
1. Feedback visual/sonoro progressivo para queimadura e desorientação.
2. Comportamento de fuga e procura de abrigo ao detectar chama.
3. Detectar sino ativado por redstone/projétil, não apenas interação manual.
4. Resistência adaptativa limitada e individual, sem imunidade permanente gratuita.
5. Reação do núcleo ainda em incubação, sem liberar a gosma como consequência automática de dano.
6. Testes reais de tempo, vínculo, multiplayer e desempenho.

## Validação
A lógica pura, persistência/migração e transições são cobertas por testes Node. A bateria geral final tem **198 testes aprovados** e o verificador confirma 72 JS/MJS, 37 JSON e 147/147 referências de áudio. O runtime Bedrock real não foi executado; eventos de dano, remoção definitiva, separação, efeitos e inventário precisam de validação in-game.
