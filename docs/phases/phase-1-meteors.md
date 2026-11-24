# Fase 1 — Meteoros e impacto

Status: **em andamento**. Fase 2 só começa depois dos critérios essenciais.

## Implementado nas versões 1.6.29–1.6.34
- Perfil por bioma com Dimension.getBiome na API 2.11.0 e fallback por blocos.
- Cratera adaptativa, terreno/água, fragmentos e gosma em superfície seca.
- Pré-validação e revalidação do centro antes do impacto.
- Cratera em lotes; sequência visual com um callback pendente por vez.
- Marcação persistente de blocos colocados, compactação por coluna, indexação e migração.
- Falhas de leitura/gravação são fail-closed.
- Centro precisa escavar profundidade completa e receber o piso meteórico para liberar payload.
- Água decorativa limitada a 256 leituras.
- Integração Node carrega o módulo de meteoros com Script API falsa e simula impacto válido, falha do centro e construção marcada.

## Testes automatizados
- 1.6.34: 114 testes aprovados; 0 falhas.
- 66 JS/MJS e 33 JSONs.
- 330 arquivos do RP além do manifesto idênticos à 1.6.33; 147 OGG e 144 PNG íntegros.
- Patch aplicado sobre cópia limpa: 458 arquivos comparados, sem diferenças.

## Pendências para encerrar
1. Confirmar eventos de colocação/quebra no Bedrock Android.
2. Fechar e reabrir o mundo e confirmar persistência.
3. Testar floresta, selva, manguezal, deserto, neve, montanha, campo aberto e oceano.
4. Verificar chunk unload, interrupção do lote e recuperação.
5. Observar desempenho móvel em crateras aquáticas e grandes.
6. Confirmar partículas, sons, altura da queda e getBiome no jogo.
7. Reavaliar proteção de construções antigas e extensas de blocos naturais.

## Próxima fase
Após a fase 1, começar incubação persistente do núcleo do meteoro.
