# Fase 1 — Meteoros e impacto

Status: **em andamento**. A fase 2 só deve começar após a validação dos critérios essenciais.

## Implementado nas versões 1.6.29–1.6.32
- Impacto adaptativo por bioma, com consulta direta Dimension.getBiome na Script API 2.11.0 e fallback por blocos.
- Efeitos, paletas, crateras e distribuição de fragmentos ajustados a terreno e água.
- Pré-validação e revalidação do ponto de impacto.
- Geração da cratera em lotes distribuídos por ticks.
- Marcações persistentes de blocos colocados pelo jogador, compactadas por coluna X/Z, com migração e índice rápido.
- Proteção conservadora de colunas com troncos e folhagem detectada.
- Fragmentos e gosma não são liberados submersos; busca de superfície seca segura.
- API estável 2.11.0/2.3.0, min_engine_version 1.26.60 e correção de Entity.isValid.

## Testes automatizados
- 1.6.32: 80 testes Node aprovados; 0 falhas.
- 60 scripts JS/MJS e 33 JSONs verificados.
- 309 arquivos de payload do RP idênticos à 1.6.31; 144 PNGs e 147 OGGs íntegros.

## Pendências para encerrar
1. Confirmar no Bedrock Android se os eventos de colocação e quebra registram as marcas.
2. Fechar e reabrir o mundo e confirmar persistência.
3. Testar impactos em floresta, selva, manguezal, deserto, neve, montanha, terreno aberto e oceano.
4. Verificar interrupções do impacto e garantir que não deixem cratera ou gosma em estado inconsistente.
5. Observar desempenho no Android, sobretudo em crateras aquáticas.
6. Confirmar partículas, sons, altura de queda, detritos e consulta de bioma em runtime.
7. Reavaliar proteção de construções antigas e extensas compostas por blocos naturais.

## Próxima etapa
Quando os critérios essenciais forem validados, avançar para a fase 2: incubação persistente do núcleo do meteoro.