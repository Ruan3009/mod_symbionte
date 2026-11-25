# Symbiote Spider — Minecraft Bedrock

Repositório do addon Symbiote Spider, separado do projeto Mark II.

## Versão atual
- **1.6.39 — Crater Column Integrity**
- Minecraft mínimo: **1.26.60**; APIs estáveis `@minecraft/server` 2.11.0 e `@minecraft/server-ui` 2.3.0.
- Testes automatizados Node.js: **133 aprovados, 0 falhas**.
- Verificação estrutural: **66 JS/MJS e 33 JSONs**; 147/147 referências de áudio verificadas.
- Teste real no Bedrock Android 1.26.66.1: pendente; o aparelho do usuário está temporariamente indisponível.

## Estado das fases
- Fase 1 — meteoros e impacto: **em andamento**.
- Fase 2 — incubação persistente do núcleo: **não iniciada**.
- [Roteiro das nove fases](docs/PHASE_ROADMAP_PTBR.md)
- [Critérios da fase 1](docs/phases/phase-1-meteors.md)

## Documentação 1.6.39
- [Changelog](docs/releases/v1.6.39/CHANGELOG.md)
- [Relatório QA](docs/releases/v1.6.39/QA_REPORT.md)
- [Artefatos e checksums](docs/releases/v1.6.39/ARTIFACTS.md)
- [SHA256SUMS](docs/releases/v1.6.39/SHA256SUMS.txt)
- [Patch 1.6.38 → 1.6.39](patches/v1.6.39_from_v1.6.38/README.md)

## Regra de proteção de construções
A trava persistente `ss:meteor_build_marks_overflow` bloqueia todos os meteoros quando a capacidade de marcações se esgota, em vez de descartar marcas antigas. A trava precisa de manutenção/auditoria explícita para ser removida. O diagnóstico reconhece essa trava mesmo se a lista principal estiver ilegível.

## Mudança técnica 1.6.39
A geração da cratera agora conta colunas não verificadas e escavações incompletas. Mesmo com o centro concluído, fragmentos e simbiontes não são liberados se alguma outra coluna da cratera falhar. Árvores naturais reconhecidas continuam sendo exclusões intencionais.

## Limitações importantes
Os testes Node e mocks não substituem execução dentro do Minecraft. A 1.6.39 não implementa retomada persistente de um impacto interrompido; essa recuperação ainda precisa de desenho seguro para evitar duplicar escavações ou entidades. Também é necessário testar eventos de construção, persistência, biomas, água, efeitos e desempenho no Bedrock Android quando houver aparelho disponível.

O GitHub contém documentação e deltas/patches textuais. O MCADDON e o ZIP-fonte binários completos são distribuídos separadamente; este repositório ainda não é um espelho integral de todos os recursos binários.
