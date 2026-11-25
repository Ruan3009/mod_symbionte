# Symbiote Spider — Minecraft Bedrock

Repositório de desenvolvimento do addon Symbiote Spider, separado do projeto Mark II.

## Versão atual
- **1.6.41 — Per-Entity Impact Payload Recovery**
- Minecraft mínimo: **1.26.60**; APIs estáveis `@minecraft/server` 2.11.0 e `@minecraft/server-ui` 2.3.0.
- Testes automatizados Node.js: **142 aprovados, 0 falhas**.
- Verificação estrutural: **66 JS/MJS e 33 JSONs**; 147/147 referências de áudio.
- Teste dentro do Minecraft Android 1.26.66.1: pendente.

## Estado das fases
- Fase 1 — meteoros e impactos: **em andamento**.
- Fase 2 — incubação persistente do núcleo: **não iniciada**.
- [Roteiro das nove fases](docs/PHASE_ROADMAP_PTBR.md)
- [Critérios da fase 1](docs/phases/phase-1-meteors.md)

## Mudança desta versão
A 1.6.41 divide a liberação final em entradas persistentes independentes por fragmento e simbionte. Cada spawn tem uma intenção gravada antes da chamada; tags exclusivas permitem reconhecer entidades criadas antes de uma falha no checkpoint. Entradas sem confirmação ficam como incertas e não são repetidas às cegas, enquanto as demais pendentes continuam. O diário de terreno da 1.6.40 permanece compatível.

## Documentação
- [Changelog 1.6.41](docs/releases/v1.6.41/CHANGELOG.md)
- [Relatório QA 1.6.41](docs/releases/v1.6.40/QA_REPORT.md)
- [Instalação e resumo 1.6.41](docs/releases/v1.6.40/README_PTBR.md)
- [Artefatos e hashes 1.6.41](docs/releases/v1.6.40/ARTIFACTS.md)
- [Checksums](docs/releases/v1.6.40/SHA256SUMS.txt)
- [Patch incremental](patches/v1.6.41_from_v1.6.40/README.md)

Os binários instaláveis e o ZIP-fonte completo são distribuídos separadamente; o repositório GitHub contém documentação e patch incremental codificado, não um espelho integral dos binários. Testes Node e mocks não substituem execução dentro do Minecraft.
