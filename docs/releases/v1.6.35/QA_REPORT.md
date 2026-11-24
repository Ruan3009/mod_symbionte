# QA — Symbiote Spider 1.6.35

## Resultado automatizado
- npm test: **117 aprovados, 0 falhas**.
- npm run check: **66 JS/MJS** verificados e **33 JSONs** parseados.
- @minecraft/server 2.11.0 e @minecraft/server-ui 2.3.0 estáveis; min_engine_version 1.26.60.
- 147/147 referências de voz conferidas.

## Novos cenários simulados (Script API falsa)
1. Falha na leitura da propriedade persistente de proteção: impacto bloqueado, nenhum bloco alterado; após a recuperação, o impacto funciona.
2. Falha na gravação de marca colocada pelo jogador: impacto bloqueado até a gravação ter sucesso; após a recuperação, o impacto prossegue sem remover marcas anteriores.
3. Falha ao agendar um lote posterior: execução abortada e nenhum fragmento ou simbionte liberado.

Os três cenários importam o módulo real meteor_events.js e usam um mundo falso. Não são testes do motor Minecraft.

## Preservação e pacote
- 330 arquivos de conteúdo do RP byte a byte idênticos à 1.6.34; somente manifest.json do RP mudou.
- 147 OGGs decodificados sem erro; 144 PNGs íntegros.
- UUIDs e dependências preservados; manifestos BP/RP 1.6.35.
- BP, RP, MCADDON e ZIP-fonte conferidos por CRC e leitura interna dos manifestos.
- Patch 1.6.34 → 1.6.35 aplicado em cópia limpa e comparado com a árvore final: 468 arquivos, zero divergências.

## Não comprovado
- Não foi executado Minecraft Bedrock Android 1.26.66.1 nesta sessão.
- Permanecem pendentes inicialização real da Script API, getBiome, eventos de construção, dynamic properties, renderização, chunks descarregados e desempenho móvel.

## Estado
- Fase 1: em andamento.
- Fase 2: não iniciada.
