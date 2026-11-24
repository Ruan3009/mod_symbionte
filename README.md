# Symbiote Spider — Minecraft Bedrock

Repositório de desenvolvimento do addon Symbiote Spider, separado do projeto Mark II.

## Versão atual
- **1.6.35 — Meteor Simulation Coverage**
- Minecraft mínimo declarado: **1.26.60**.
- Script API estável: **@minecraft/server 2.11.0** e **@minecraft/server-ui 2.3.0**.
- Testes automatizados Node.js: **117 aprovados, 0 falhas**.
- Verificação estrutural: **66 JS/MJS e 33 JSONs**.
- Simulações integradas: módulo real de meteoros executado com Script API falsa, mundo/blocos simulados.
- Teste real no Minecraft Android 1.26.66.1: pendente; o usuário está temporariamente sem telefone para testar.

## Estado das fases
- Fase 1 — meteoros e impacto: **em andamento**.
- Fase 2 — incubação persistente do núcleo: **não iniciada**.

## Arquivos no repositório
- `docs/releases/`: changelogs, QA reports, README técnico e checksums.
- `docs/PHASE_ROADMAP_PTBR.md`: roteiro das nove fases.
- `docs/phases/phase-1-meteors.md`: critérios de conclusão da fase 1.
- `patches/`: deltas de atualização codificados em Base64 e instruções de reconstrução.
- Os binários MCADDON e ZIP-fonte completos são distribuídos separadamente; este repositório ainda não é espelho integral de todos os recursos binários.

## Regras
1. Cada versão parte da última fonte validada; nunca rebaixar sem autorização.
2. Preservar UUIDs, modelos, geometrias, texturas, animações, controladores, itens, habilidades, diálogos e áudio.
3. Testes Node e mocks não substituem a validação dentro do Minecraft Bedrock Android.
4. Não avançar de fase até cumprir os critérios da fase atual.
5. Não misturar este projeto com o repositório mod-mark-2.

## Documentação atual
- [Changelog 1.6.35](docs/releases/v1.6.35/CHANGELOG.md)
- [Relatório QA 1.6.35](docs/releases/v1.6.35/QA_REPORT.md)
- [Checksums 1.6.35](docs/releases/v1.6.35/ARTIFACTS.md)
- [Roteiro das nove fases](docs/PHASE_ROADMAP_PTBR.md)
