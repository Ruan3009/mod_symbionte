# Symbiote Spider 1.6.38 — Coordinate Boundary Verification

Continuação direta da 1.6.37. Compatibilidade declarada: Minecraft 1.26.60+; APIs estáveis `@minecraft/server` 2.11.0 e `@minecraft/server-ui` 2.3.0.

## O que mudou
A versão acrescenta testes determinísticos para coordenadas negativas, arredondamento por `Math.floor`, limites horizontais do mundo, extremos de altura e isolamento de coordenadas entre Overworld, Nether e End. São testes de regressão; não alteram o comportamento das crateras no jogo.

## Resultados
- 131 testes aprovados, 0 falhas.
- 66 scripts JS/MJS e 33 JSONs verificados.
- Resource Pack com 331 arquivos; 330 além do manifesto principal idênticos à 1.6.37.
- 147 OGGs e 144 PNGs íntegros.
- Patch replay em cópia limpa: 497 arquivos, zero divergências.
- ZIP-fonte extraído: 498 arquivos, sem diferenças da árvore de desenvolvimento; testes e checks passaram.

Não foi executado um mundo Bedrock Android nesta sessão. A fase 1 permanece em andamento até validação real de eventos, persistência, biomas, efeitos e desempenho.
