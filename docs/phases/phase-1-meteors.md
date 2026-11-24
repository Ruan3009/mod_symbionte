# Fase 1 — Meteoros e impacto

Status: **em andamento**. A fase 2 só começa depois que os critérios essenciais forem cobertos e os resultados/limitações estiverem registrados.

## Implementado nas versões 1.6.29–1.6.35
- Perfil ambiental por bioma com Dimension.getBiome na Script API 2.11.0 e fallback por blocos próximos.
- Impacto adaptado a terreno seco, árvores, encostas e água; cratera/fragmentos em lotes.
- Pré-validação e revalidação do centro antes do impacto.
- Marcação persistente de blocos colocados pelo jogador, compactação por coluna X/Z, indexação e migração.
- Proteção conservadora de troncos/folhagem identificados.
- Falhas de leitura ou gravação da proteção são fail-closed: o terreno não é tratado como livre.
- A coluna central precisa completar a escavação e receber o piso meteórico antes de liberar fragmentos ou simbiontes.
- Falha de lote, scheduler ou callback de conclusão aborta a operação e impede a liberação biológica.
- Detecção decorativa de água limitada a 256 leituras síncronas.
- Simulação integrada Node carrega o módulo real de meteoros com Script API falsa e cobre impacto válido, centro protegido, falha do piso central, falha de leitura/gravação das marcas e falha de agendamento.

## Testes automatizados
- 1.6.35: **117 testes aprovados, 0 falhas**.
- 66 JS/MJS e 33 JSONs verificados.
- 330 arquivos de conteúdo do RP, excluindo manifest.json, idênticos à 1.6.34; 147 OGG e 144 PNG íntegros.
- Patch 1.6.34 → 1.6.35 aplicado em cópia limpa: 468 arquivos, sem diferenças.

## O que as simulações NÃO comprovam
- Inicialização real da Script API 2.11.0 dentro do Bedrock Mobile.
- Funcionamento real de Dimension.getBiome, eventos de colocação/quebra e dynamic properties.
- Persistência ao fechar e reabrir o mundo.
- Partículas, sons, chunks descarregados, desempenho no aparelho e comportamento do motor Minecraft.

## Pendências para encerrar a fase
1. Quando houver aparelho disponível, confirmar eventos de colocação/quebra e persistência após reabrir o mundo.
2. Testar floresta, selva, manguezal, deserto, neve, montanha, campo aberto e oceano.
3. Verificar interrupção/retomada de chunks e garantir que nenhum impacto parcial libere simbiontes.
4. Observar desempenho móvel em crateras terrestres e aquáticas.
5. Confirmar partículas, sons, altura da queda e consulta do bioma em runtime.
6. Reavaliar proteção de construções antigas e extensas formadas por blocos naturais.

## Próxima fase
Depois da fase 1, começar a incubação persistente do núcleo do meteoro. Ela ainda não foi iniciada.
