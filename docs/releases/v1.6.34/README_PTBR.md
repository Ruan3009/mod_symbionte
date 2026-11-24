# Symbiote Spider 1.6.34 — Meteor Integrity & Failure Safety

Continuação direta da 1.6.33, direcionada ao Bedrock 1.26.60+ com @minecraft/server 2.11.0 e @minecraft/server-ui 2.3.0 estáveis.

## O que mudou
- Proteção de construções continua fail-closed: erro de leitura ou gravação não é interpretado como terreno livre.
- O centro da cratera precisa completar a escavação e receber o piso meteórico antes de liberar fragmentos ou simbiontes.
- Se a finalização de um lote falhar, o estado fica aborted.
- A busca decorativa de água tem orçamento rígido de 256 leituras.
- A suíte carrega o módulo de meteoros em uma Script API falsa e simula impactos completos/incompletos/protegidos.

## Testes
- 114/114 testes Node aprovados.
- 66 arquivos JS/MJS e 33 JSONs conferidos.
- 147 clipes e referências de voz, 147 OGGs e 144 PNGs validados.
- 330 arquivos do RP além do manifesto continuam idênticos à 1.6.33.

## Limite
Os testes usam mocks e simulações, não substituem um teste dentro do Minecraft Bedrock Mobile 1.26.66.1. A fase 1 permanece aberta até confirmar execução e persistência no jogo.
