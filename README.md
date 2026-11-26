# Symbiote Spider — Minecraft Bedrock

Repositório de desenvolvimento do addon Symbiote Spider, separado do projeto Mark II.

## Versão atual
- **1.6.43 — Meteor Core Incubation**
- Minecraft mínimo: **1.26.60**; APIs estáveis `@minecraft/server` 2.11.0 e `@minecraft/server-ui` 2.3.0.
- Testes automatizados Node.js: **167 aprovados, 0 falhas**.
- Verificação estrutural: **70 JS/MJS e 35 JSONs**; 147/147 referências de áudio.
- Teste dentro do Minecraft Android 1.26.66.1: pendente.

## Estado das fases
- Fase 1 — meteoros e impactos: **implementação concluída; teste real externo pendente**.
- Fase 2 — núcleo e incubação: **em andamento**.
- [Roteiro das nove fases](docs/PHASE_ROADMAP_PTBR.md)
- [Critérios da fase 1](docs/phases/phase-1-meteors.md)

## Mudança desta versão
A 1.6.43 inicia a fase 2: novos impactos deixam um núcleo persistente `ss:meteor_core` em vez de liberar a gosma imediatamente. O núcleo passa por selado, despertando, ativo e pronto, com duração-base de 6.000 ticks e modificadores ambientais. A incubação pausa enquanto a região não está carregada e continua do último checkpoint salvo. A gosma só é criada depois da maturação e recebe espécie, estado e identidade registrados no núcleo.

A fase 1 foi fechada no nível de implementação e testes automatizados. Ensaios dentro do Bedrock real continuam pendentes, mas não bloqueiam o desenvolvimento das próximas fases.

## Documentação
- [Changelog 1.6.43](docs/releases/v1.6.43/CHANGELOG.md)
- [Relatório QA 1.6.43](docs/releases/v1.6.43/QA_REPORT.md)
- [Instalação e resumo 1.6.43](docs/releases/v1.6.43/README_PTBR.md)
- [Artefatos e hashes 1.6.43](docs/releases/v1.6.43/ARTIFACTS.md)
- [Checksums](docs/releases/v1.6.43/SHA256SUMS.txt)
- [Patch incremental](patches/v1.6.43_from_v1.6.42/README.md)
- [Plano da fase 2](docs/phases/phase-2-incubation.md)
- [Plano de vocabulário e voz (fase 4A)](docs/phases/phase-4-language-voice.md)

Os binários instaláveis, ZIP-fonte completo e patch binário são distribuídos separadamente desta documentação; o repositório GitHub mantém o roteiro e os relatórios, não um espelho integral dos pacotes. Testes Node e mocks não substituem execução dentro do Minecraft.
