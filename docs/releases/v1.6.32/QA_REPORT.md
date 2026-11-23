# Relatório QA — Symbiote Spider 1.6.32

## Configuração
- Base imediata: 1.6.31 Meteor Compatibility.
- Minecraft mínimo declarado: 1.26.60.
- APIs estáveis: @minecraft/server 2.11.0 e @minecraft/server-ui 2.3.0.
- UUIDs BP/RP e UUIDs dos módulos preservados.

## Testes automatizados
- npm test: 80 aprovados, 0 falhas, em Node.js.
- Inclui testes de Entity.isValid booleano, compatibilidade com objeto legado, null/undefined e getter com exceção.
- Mantém testes de meteoros, proteção, ambiente, água, cache, itens, habilidades, autonomia, vínculos, modelos e animações.

## Verificação estrutural
- npm run check: 60 JavaScript/MJS verificados; 33 JSON parseados.
- BP/RP 1.6.32, min_engine 1.26.60, dependências de API estável e UUIDs conferidos.
- 147/147 referências de voz conferidas.

## Preservação de recursos
- Comparação da 1.6.31 com 1.6.32: 309 arquivos de payload não documentais do RP byte a byte idênticos.
- manifest.json alterado para versão 1.6.32; três documentos Markdown adicionados ao RP.
- 144 PNGs passaram na validação de integridade.
- 147 OGGs decodificados por FFmpeg sem erro.
- Nenhum arquivo de modelo, geometria, textura, animação, controlador, item, diálogo ou áudio foi modificado.

## Empacotamento e patch
- Behavior Pack, Resource Pack, MCADDON e ZIP-fonte passaram na verificação CRC.
- Manifestos e dependências foram lidos de dentro dos pacotes finais.
- O delta 1.6.31 → 1.6.32 foi aplicado a uma cópia limpa; 434 arquivos comparados, sem ausências, extras ou diferenças.

## Não comprovado em runtime
- Não foi executado Minecraft Bedrock Android 1.26.66.1.
- Permanecem pendentes: inicialização real de Script API 2.11, interface server-ui 2.3, getBiome, eventos de construção, persistência ao reabrir mundo, efeitos, água e desempenho em aparelho.

## Estado
- Fase 1 (meteoros e impacto): em andamento, aguardando teste real no jogo.
- Fase 2 (incubação persistente do núcleo): não iniciada.