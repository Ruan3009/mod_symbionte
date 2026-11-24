# Symbiote Spider — Minecraft Bedrock

Repositório de desenvolvimento do addon Symbiote Spider, separado do projeto Mark II.

## Versão atual
- **1.6.37 — Persisted Lock Diagnostics**
- Minecraft mínimo: **1.26.60**; APIs estáveis `@minecraft/server` 2.11.0 e `@minecraft/server-ui` 2.3.0.
- Testes automatizados: **127 aprovados, 0 falhas**.
- Verificação estrutural: **66 JS/MJS e 33 JSONs**.
- Resource Pack: 330 arquivos além do manifesto principal idênticos à 1.6.36; 147 OGGs e 144 PNGs íntegros.
- Teste Bedrock Android 1.26.66.1: pendente; usuário temporariamente sem aparelho.

## Mudança principal
A trava persistente `ss:meteor_build_marks_overflow` é lida antes da lista de marcações. Mesmo se a lista estiver corrompida ou temporariamente ilegível, o diagnóstico informa que a trava separada está salva; os impactos continuam bloqueados.

## Fases
- Fase 1 — meteoros e impacto: em andamento.
- Fase 2 — incubação do núcleo: não iniciada.
- [Roteiro das nove fases](docs/PHASE_ROADMAP_PTBR.md)
- [Critérios da fase 1](docs/phases/phase-1-meteors.md)

## Releases e QA
- [Changelog 1.6.37](docs/releases/v1.6.37/CHANGELOG.md)
- [Relatório QA 1.6.37](docs/releases/v1.6.37/QA_REPORT.md)
- [Artefatos e hashes](docs/releases/v1.6.37/ARTIFACTS.md)
- [SHA256SUMS](docs/releases/v1.6.37/SHA256SUMS.txt)

O GitHub contém documentação e arquivos de controle; o MCADDON e ZIP-fonte completos são distribuídos separadamente. Testes Node e mocks não substituem execução no Minecraft.
