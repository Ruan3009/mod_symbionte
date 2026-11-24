# Symbiote Spider — Minecraft Bedrock

Repositório do addon Symbiote Spider, separado do projeto Mark II.

## Versão atual
- **1.6.36 — Build Protection Capacity Lock**
- Minecraft mínimo: **1.26.60**; APIs estáveis `@minecraft/server` 2.11.0 e `@minecraft/server-ui` 2.3.0.
- Testes automatizados: **125 aprovados, 0 falhas**.
- Verificação estrutural: **66 JS/MJS e 33 JSONs**.
- Comparação de recursos: 330 arquivos do RP idênticos à 1.6.35 (somente o manifesto principal mudou); 147 OGGs e 144 PNGs íntegros.
- Bedrock Android 1.26.66.1 in-game: teste pendente, pois o usuário está temporariamente sem o aparelho.

## Estado das fases
- Fase 1 — meteoros e impactos: **em andamento**.
- Fase 2 — incubação persistente do núcleo: **não iniciada**.

## Mudança central da 1.6.36
A proteção não descarta marcações antigas ao atingir 1.000 colunas ou 30.000 caracteres. Em vez disso, ativa `ss:meteor_build_marks_overflow` e bloqueia globalmente todos os meteoros. JSON corrompido também bloqueia os impactos e não é sobrescrito como lista vazia. A trava exige manutenção/auditoria explícita para ser removida. Se a própria gravação da trava falhar, a sessão atual segue bloqueada, mas a persistência precisa ser resolvida e confirmada.

## Documentação
- [Changelog 1.6.36](docs/releases/v1.6.36/CHANGELOG.md)
- [QA 1.6.36](docs/releases/v1.6.36/QA_REPORT.md)
- [Artefatos e checksums](docs/releases/v1.6.36/ARTIFACTS.md)
- [Roteiro das nove fases](docs/PHASE_ROADMAP_PTBR.md)
- [Critérios da fase 1](docs/phases/phase-1-meteors.md)

## Regras
Não regredir sem autorização; preservar UUIDs e recursos existentes; diferenciar mocks de testes reais no Bedrock; não avançar de fase antes de cumprir os critérios.
