# Fase 1 — Meteoros e impacto

Status: **em andamento**. A fase 2 não deve começar até que os critérios essenciais desta fase tenham sido avaliados.

## Implementado nas versões 1.6.29–1.6.31
- Perfil visual/ambiental por bioma quando a consulta é disponível, com inferência local por vegetação na Script API 1.17.0.
- Impacto adaptado a terra, água e terreno natural; cratera e detritos distribuídos em lotes.
- Revalidação do local antes do impacto e proteção por marcações persistentes de blocos colocados.
- Proteção conservadora para colunas com troncos e folhagem identificada.
- Busca de superfície seca para liberar simbiontes; não gerar gosma diretamente submersa.
- Cache de leitura durante a busca do ponto e finalização do impacto.

## Validação automatizada
- 1.6.31: 77 testes Node aprovados; 0 falhas.
- 58 arquivos JavaScript/MJS e 33 JSONs passam no check estrutural.
- CRC dos pacotes, UUIDs, dependências, arquivos PNG/OGG e conteúdo do RP verificados.

## Pendências para encerrar a fase
1. No Bedrock Android, confirmar que eventos de colocação e quebra realmente registram as marcações do jogador.
2. Fechar e reabrir o mundo e confirmar que as marcas continuam salvas.
3. Testar impacto em floresta, selva, manguezal, deserto, neve, montanha, terreno aberto e oceano.
4. Verificar que impactos interrompidos não deixam crateras incompletas nem liberam simbiontes indevidamente.
5. Observar desempenho em aparelho Android, principalmente crateras aquáticas e eventos grandes.
6. Confirmar que as partículas, sons, altura de queda e detritos aparecem corretamente no jogo.
7. Reavaliar a proteção de construções antigas e grandes; a marcação por eventos não identifica retroativamente toda estrutura natural.

## Próxima etapa
Só depois de resolver ou documentar essas pendências, avançar para a fase 2: incubação persistente do núcleo do meteoro.
