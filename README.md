# Symbiote Spider — Minecraft Bedrock

Repositório de desenvolvimento do addon Symbiote Spider, separado do projeto Mark II.

## Versão atual
- **1.6.46 — Biological Feeding & Nutrient Reserve**
- Minecraft mínimo: **1.26.60**; APIs estáveis `@minecraft/server` 2.11.0 e `@minecraft/server-ui` 2.3.0.
- Testes automatizados Node.js: **187 aprovados, 0 falhas**.
- Verificação estrutural: **70 JS/MJS e 37 JSONs**; 147/147 referências de áudio.
- Fase 1: implementação concluída; validação no Bedrock real pendente externamente.
- Fase 2: em andamento.

## Mudança da 1.6.46
O núcleo `ss:meteor_core_block` assimila o item `ss:meteor_fragment` durante a incubação. Cada fragmento acrescenta 8 pontos a uma reserva nutritiva persistente, limitada a 40. Ao nascer, a gosma recebe energia inicial de `min(100, 65 + reserva)`. No máximo cinco fragmentos podem ser assimilados.

A alimentação não acelera a incubação, não altera a taxa ambiental e não encurta a sequência de ruptura de aproximadamente três segundos. Núcleos prontos, rompendo, incertos ou liberados recusam o item. A análise normal continua disponível com a mão vazia ou segurando outro item, e agora mostra reserva e energia prevista ao nascer.

## Estado visual
A forma e as texturas da 1.6.45 foram preservadas. O bloco ainda usa `minecraft:geometry.full_block` e textura 16×16; a malha 3D da referência externa não foi integrada nesta versão. O trabalho de alimentação é independente da futura adaptação visual.

## Estado das fases
- [Roteiro das nove fases](docs/PHASE_ROADMAP_PTBR.md)
- [Fase 1 — meteoros e impacto](docs/phases/phase-1-meteors.md)
- [Fase 2 — núcleo e incubação](docs/phases/phase-2-incubation.md)
- [Fase 4A — vocabulário e voz](docs/phases/phase-4-language-voice.md)

## Documentação da 1.6.46
- [Changelog](docs/releases/v1.6.46/CHANGELOG.md)
- [Relatório QA](docs/releases/v1.6.46/QA_REPORT.md)
- [Instalação e resumo](docs/releases/v1.6.46/README_PTBR.md)
- [Artefatos e hashes](docs/releases/v1.6.46/ARTIFACTS.md)
- [Patch incremental](patches/v1.6.46_from_v1.6.45/README.md)

Os binários instaláveis e o ZIP-fonte são distribuídos separadamente; o GitHub mantém a documentação e o patch incremental, não um espelho integral dos binários. Testes Node e mocks não substituem execução dentro do Minecraft.
