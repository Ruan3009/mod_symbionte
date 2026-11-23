# Relatório QA — Symbiote Spider 1.6.31

## Base
- Continuação direta da 1.6.30.
- UUIDs BP/RP e módulos preservados.
- Script API mantida em `@minecraft/server` 1.17.0 e `@minecraft/server-ui` 1.3.0; engine mínima 1.21.60.

## Testes automatizados
- `npm test`: **77 aprovados, 0 falhas**, em Node.js.
- Cobertura adicionada para fingerprints de vegetação, ausência/falha de `Dimension.getBiome()`, prioridade do bioma explícito, fallback seguro, lote menor para água/pântano e cache da finalização de impacto.
- A suíte mantém verificações de itens, habilidades, inteligência, vínculos, geometria, animações, áudio e integração do meteoro.

## Verificação estrutural
- `npm run check`: **58** arquivos JS/MJS verificados; **33** JSONs parseados; manifestos, UUIDs, versões, dependências e 147 caminhos de voz conferidos.

## Recursos
- **312 arquivos de payload** do RP iguais, byte a byte, à 1.6.30.
- **144 PNGs** com integridade aprovada.
- **147 OGGs** decodificados com FFmpeg sem erro.
- Nenhum modelo, textura, animação, controlador, item, habilidade, diálogo ou áudio foi editado.

## Pacotes
- Dois MCpacks, MCADDON e ZIP-fonte tiveram CRC verificado.
- Manifestos e dependências recíprocas foram lidos dos pacotes finais.
- SHA-256 gerado para cada distribuição.

## Limite dos testes
- Nenhum mundo Bedrock Android foi executado nesta sessão. A Script API no runtime real, partículas, sons, desempenho móvel, eventos de construção e persistência ao reabrir o mundo ainda precisam de teste.

## Estado das fases
- Fase 1: em andamento; requer validação dentro do jogo.
- Fase 2: ainda não iniciada.
