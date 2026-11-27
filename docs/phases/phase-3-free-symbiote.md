# Fase 3 — Nascimento e autonomia da gosma livre

Status: **iniciada na 1.6.54**. Esta fase desenvolve a criatura rasteira que nasce do núcleo, antes de assumir um hospedeiro.

## Identidade das entidades
- \`ss:symbiote\`: organismo livre, rasteiro, persistente e autônomo; é a entidade que nasce do núcleo.
- \`ss:venom\`: apresentação humanoide/vinculada. Não é o organismo livre, não nasce como entidade separada e não executa a rotina de exploração.

## Autonomia livre — 1.6.54
Quando não há um hospedeiro válido em perseguição, a gosma não fica simplesmente parada:
- **Exploração:** seleciona destinos curtos em superfícies verificadas, com direção determinística por indivíduo/ciclo.
- **Busca de alimento:** quando fome/energia justificam, identifica itens alimentares caídos e se aproxima; o consumo continua usando o ciclo biológico e a transação de alimento já existente.
- **Abrigo e evasão de fogo:** fogo confirmado ou exposição crítica priorizam uma superfície segura longe de perigos reconhecidos.
- **Evasão de hostis:** detecta criaturas da família \`monster\` nas proximidades e se afasta; não inicia combate automaticamente só por perceber uma ameaça.
- **Repouso:** energia muito baixa interrompe exploração não urgente para conservar energia.
- **Perturbação sônica:** acima do limiar, a locomoção autônoma fica suspensa.

## Relógios e desempenho
- Percepção de comida/ameaças: a cada 20 ticks.
- Steering por impulsos curtos: a cada 5 ticks.
- Movimento não avança fome, energia, idade, memória ou relacionamento; esses relógios permanecem no ciclo biológico existente.
- Objetivo atual fica em propriedades dinâmicas da entidade; o último ciclo de exploração é persistido no registro biológico.
- Destinos são curtos e requerem chão seguro, dois blocos de espaço livre e posições carregadas. Não há teleporte como rotina de roaming.
- Se não houver superfície segura ou a gosma ficar presa, o destino é abandonado e recalculado.

## Próximas prioridades
1. Curiosidade e investigação contextual de estruturas/objetos, sem interações destrutivas.
2. Escolha concorrente entre alimento, abrigo e hospedeiro quando vários estímulos aparecem juntos.
3. Navegação em degraus, água e obstáculos mais complexos sem teleporte frequente.
4. Memória espacial limitada: reconhecer locais seguros, áreas perigosas e locais onde encontrou alimento.
5. Personalidade individual influenciando exploração, cautela, curiosidade e persistência.

## QA da 1.6.54
- 246 testes Node aprovados, 0 falhas.
- Checker: 74 JavaScript/MJS, 38 JSON, 147/147 referências de áudio.
- Testes cobrem prioridade de decisões, comida, abrigo, evasão, repouso, direção determinística, steering limitado, coordenadas inválidas e cooldown.
- Testes usam mocks/funções puras; não provam física, colisão, pathfinding nem desempenho no Bedrock real.

A fase 2 foi concluída em nível de implementação na 1.6.53. A validação in-game permanece pendente por indisponibilidade do dispositivo, mas não bloqueia a fase 3.
