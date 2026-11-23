# Symbiote Spider — Minecraft Bedrock

Repositório dedicado ao addon Symbiote Spider. O projeto Mark II fica em outro repositório e não faz parte desta linha.

## Versão mais recente registrada

- **1.6.31 — Meteor Compatibility**
- Base imediata: 1.6.30 Meteor Safety.
- Fase 1 (meteoros e impacto): **em andamento**.
- Fase 2 (incubação persistente do núcleo): ainda não iniciada.
- Testes automatizados Node.js: **77 aprovados, 0 falhas**.
- Teste real no Minecraft Bedrock Android: pendente.

## Conteúdo preservado no GitHub

- `docs/releases/`: changelogs, QA reports e documentação das versões.
- `patches/v1.6.31_from_v1.6.30.patch.gz`: patch binário compactado com o delta exato de código da 1.6.30 para a 1.6.31.
- `docs/phases/phase-1-meteors.md`: critérios e pendências para encerrar a fase 1.

**Importante:** este repositório contém documentação e o patch de atualização; ele ainda não é um espelho integral do ZIP-fonte/Resource Pack. O addon instalável e o ZIP-fonte completo da 1.6.31 foram distribuídos separadamente para o usuário. Não considerar os arquivos completos do pack como backup no GitHub até que toda a árvore de fonte e mídia seja publicada.

## Regras do projeto

1. Cada versão parte da última versão confirmada; nunca rebaixar a base sem autorização.
2. Preservar UUIDs, identidade, diálogos, habilidades, modelos, texturas, animações e áudio, salvo necessidade registrada.
3. Não declarar uma fase concluída só com testes Node: validar no Bedrock Android quando necessário.
4. Não misturar este projeto com o repositório `mod-mark-2`.
5. Só avançar para a próxima fase quando a fase atual atender aos critérios documentados.

## Dependências atuais do addon

- `@minecraft/server`: 1.17.0.
- `@minecraft/server-ui`: 1.3.0.
- `min_engine_version`: 1.21.60.

Veja o [Changelog 1.6.31](docs/releases/v1.6.31/CHANGELOG.md), o [Relatório QA 1.6.31](docs/releases/v1.6.31/QA_REPORT.md) e o [README técnico 1.6.31](docs/releases/v1.6.31/README_PTBR.md).
