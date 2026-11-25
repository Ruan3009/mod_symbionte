# Symbiote Spider — Minecraft Bedrock

Repositório de desenvolvimento do addon Symbiote Spider, separado do projeto Mark II.

## Versão atual
- **1.6.40 — Persistent Impact Recovery**
- Minecraft mínimo: **1.26.60**; APIs estáveis `@minecraft/server` 2.11.0 e `@minecraft/server-ui` 2.3.0.
- Testes automatizados Node.js: **138 aprovados, 0 falhas**.
- Verificação estrutural: **66 JS/MJS e 33 JSONs**; 147/147 referências de áudio.
- Teste dentro do Minecraft Android 1.26.66.1: pendente.

## Estado das fases
- Fase 1 — meteoros e impactos: **em andamento**.
- Fase 2 — incubação persistente do núcleo: **não iniciada**.
- [Roteiro das nove fases](docs/PHASE_ROADMAP_PTBR.md)
- [Critérios da fase 1](docs/phases/phase-1-meteors.md)

## Mudança desta versão
A 1.6.40 salva um diário persistente de impacto e de cada coluna da cratera. A retomada reconhece blocos já escritos, pausa quando uma região fica indisponível e preserva blocos que mudaram enquanto o impacto estava parado. O estágio do payload usa at-most-once para impedir duplicatas, com possibilidade de liberação parcial se o jogo fechar durante essa etapa.

## Documentação
- [Changelog 1.6.40](docs/releases/v1.6.40/CHANGELOG.md)
- [Relatório QA 1.6.40](docs/releases/v1.6.40/QA_REPORT.md)
- [Instalação e resumo](docs/releases/v1.6.40/README_PTBR.md)
- [Artefatos e hashes](docs/releases/v1.6.40/ARTIFACTS.md)
- [Checksums](docs/releases/v1.6.40/SHA256SUMS.txt)
- [Patch incremental](patches/v1.6.40_from_v1.6.39/README.md)

Os binários instaláveis e o ZIP-fonte completo são distribuídos separadamente; o repositório GitHub contém documentação e patch incremental codificado, não um espelho integral dos binários. Testes Node e mocks não substituem execução dentro do Minecraft.
