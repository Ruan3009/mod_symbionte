# Symbiote Spider — Minecraft Bedrock

Repositório de desenvolvimento do addon Symbiote Spider para Minecraft Bedrock (Android).

> Projeto separado do repositório `mod-mark-2`. Não misturar os arquivos dos dois projetos.

## Linha de versões

- **1.6.28 — Control & Playability:** base enviada pelo usuário.
- **1.6.29 — Meteor Evolution:** primeira evolução do sistema de impacto de meteoros.
- **1.6.30 — Meteor Safety:** proteção de construções, compactação e indexação de marcações, proteção contra escavação de troncos, ajustes em impactos aquáticos e geração em lotes.

## Estado atual

- Fase 1 — Meteoros e impacto: **em andamento**.
- Fase 2 — Incubação persistente do núcleo: **não iniciada**.
- Validação automatizada da 1.6.30: 70 testes aprovados no ambiente Node.js.
- Validação real no Minecraft Bedrock Android: pendente.

## Organização planejada

- `SymbioteSpider_BP/`: Behavior Pack.
- `SymbioteSpider_RP/`: Resource Pack.
- `docs/`: changelogs, relatórios de QA, decisões técnicas e roadmap.
- `releases/`: referências e checksums de versões distribuíveis.

## Regra de preservação

Cada versão deve partir da última versão confirmada. Não remover modelos, geometrias, texturas, animações, áudios, itens, diálogos ou habilidades existentes sem necessidade técnica e sem registrar a mudança. Não avançar de fase até que os critérios da fase atual estejam atendidos.

## Limitações de validação

Testes executados em Node.js verificam lógica isolada, estrutura, JSON, imports, integridade e empacotamento. Eles não substituem testes dentro do Minecraft Bedrock Android. Não declarar runtime confirmado sem teste real no jogo.
