# Symbiote Spider 1.6.31 — Meteor Compatibility

Esta versão corrige a dependência prematura de `Dimension.getBiome()`. Como o addon declara `@minecraft/server` 1.17.0, a classificação ambiental não depende desse método introduzido na Script API 2.3.0.

Quando o método não existe, o sistema amostra oito colunas próximas e até quatro blocos abaixo do topo de cada uma. Identificadores de vegetação dão pistas para floresta, selva/bambu, manguezal ou ambiente fúngico. O resultado é aproximado, não uma leitura exata do bioma.

Impactos aquáticos passam a processar duas colunas por tick; pântano/manguezal, quatro; terreno seco, dez. A finalização reutiliza um cache ao posicionar fumaça, fragmentos e simbiontes.

**Verificações:** 77 testes Node aprovados; 58 JS/MJS; 33 JSONs; 312 arquivos de payload do RP idênticos à base; 144 PNGs e 147 OGGs íntegros.

**Importante:** ainda não houve teste real no Minecraft Bedrock Android. A fase 1 permanece em andamento.
