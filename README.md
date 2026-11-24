# Symbiote Spider — Minecraft Bedrock

Repositório do addon Symbiote Spider, separado do projeto Mark II.

## Versão atual
- **1.6.38 — Coordinate Boundary Verification**
- Minecraft mínimo: **1.26.60**; APIs estáveis `@minecraft/server` 2.11.0 e `@minecraft/server-ui` 2.3.0.
- Testes automatizados: **131 aprovados, 0 falhas**.
- Verificação estrutural: **66 JS/MJS e 33 JSONs**.
- Resource Pack: 331 arquivos totais; 330 arquivos além do manifesto principal byte a byte idênticos à 1.6.37.
- 147 OGGs e 144 PNGs íntegros.
- Teste real no Bedrock Android 1.26.66.1: pendente; o usuário está temporariamente sem aparelho.

## Estado das fases
- Fase 1 — meteoros e impacto: **em andamento**.
- Fase 2 — incubação persistente do núcleo: **não iniciada**.
- [Roteiro das nove fases](docs/PHASE_ROADMAP_PTBR.md)
- [Critérios da fase 1](docs/phases/phase-1-meteors.md)

## Documentação 1.6.38
- [Changelog](docs/releases/v1.6.38/CHANGELOG.md)
- [Relatório QA](docs/releases/v1.6.38/QA_REPORT.md)
- [Artefatos e checksums](docs/releases/v1.6.38/ARTIFACTS.md)
- [SHA256SUMS](docs/releases/v1.6.38/SHA256SUMS.txt)
- [Patch 1.6.37 → 1.6.38](patches/v1.6.38_from_v1.6.37/README.md)

## Regra de proteção de construções
A trava persistente `ss:meteor_build_marks_overflow` bloqueia todos os meteoros quando a capacidade de marcações se esgota, em vez de descartar marcas antigas. A trava precisa de manutenção/auditoria explícita para ser removida. A 1.6.37 garante que o diagnóstico reconheça essa trava mesmo se a lista principal estiver corrompida ou ilegível.

## Limitações importantes
Os testes Node e mocks não substituem execução dentro do Minecraft. Ainda é necessário testar eventos de construção, persistência ao reabrir o mundo, biomas, água, efeitos e desempenho no Bedrock Android quando houver aparelho disponível.

O GitHub contém documentação e deltas/patches textuais. O MCADDON e o ZIP-fonte binários completos são distribuídos separadamente; este repositório ainda não é um espelho integral de todos os recursos binários.
