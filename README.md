# Symbiote Spider — Minecraft Bedrock

Repositório de desenvolvimento do addon Symbiote Spider, separado do projeto Mark II.

## Versão atual
- **1.6.42 — Entity State Alignment**
- Minecraft mínimo: **1.26.60**; APIs estáveis `@minecraft/server` 2.11.0 e `@minecraft/server-ui` 2.3.0.
- Testes automatizados Node.js: **151 aprovados, 0 falhas**.
- Verificação estrutural: **68 JS/MJS e 33 JSONs**; 147/147 referências de áudio.
- Teste dentro do Minecraft Android 1.26.66.1: pendente.

## Estado das fases
- Fase 1 — meteoros e impactos: **em andamento**.
- Fase 2 — incubação persistente do núcleo: **não iniciada**.
- [Roteiro das nove fases](docs/PHASE_ROADMAP_PTBR.md)
- [Critérios da fase 1](docs/phases/phase-1-meteors.md)

## Mudança desta versão
A 1.6.42 corrige a divergência entre a propriedade dinâmica e a propriedade de componente `ss:state`: agora o estado escolhido para a gosma é o mesmo que a IA lê. A espécie visual também é validada antes da tag de recuperação, as propriedades essenciais são confirmadas e mundos 1.6.41 migram o estado legado.

## Documentação
- [Changelog 1.6.42](docs/releases/v1.6.42/CHANGELOG.md)
- [Relatório QA 1.6.42](docs/releases/v1.6.42/QA_REPORT.md)
- [Instalação e resumo 1.6.42](docs/releases/v1.6.42/README_PTBR.md)
- [Artefatos e hashes 1.6.42](docs/releases/v1.6.42/ARTIFACTS.md)
- [Checksums](docs/releases/v1.6.42/SHA256SUMS.txt)
- [Patch incremental](patches/v1.6.42_from_v1.6.41/README.md)

Os binários instaláveis e o ZIP-fonte completo são distribuídos separadamente; o repositório GitHub contém documentação e patch incremental codificado, não um espelho integral dos binários. Testes Node e mocks não substituem execução dentro do Minecraft.
