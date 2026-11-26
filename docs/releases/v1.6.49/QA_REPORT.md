# QA — Symbiote Spider 1.6.49

- `npm test`: 208 aprovados, 0 falhas.
- `npm run check`: 72 JS/MJS, 37 JSON, versão e dependências estáveis 2.11.0/2.3.0.
- 147/147 referências de áudio corretas; os 147 OGGs são byte a byte idênticos a 1.6.48.
- O patch da 1.6.48 foi aplicado a cópia limpa e gerou exatamente os mesmos 632 arquivos da fonte final; nenhum arquivo removido.
- Testes novos cobrem callback de clique/toque, transação de alimentação, backup de índice, conflito de backup, poda de entradas obsoletas carregadas, regiões descarregadas, recuperação Criativo, erros não reparáveis e não duplicação do nascimento.
- BP/RP extraídos do MCADDON comparados aos pacotes; MCADDON contém só os dois packs; CRC e hashes verificados.

## Limitações
Bedrock Android 1.26.66.1 não foi executado. Mocks não confirmam toque, inventário real, reinício/chunk reload, efeitos ou desempenho. Núcleo ainda usa `minecraft:geometry.full_block` e textura 16×16; malha Void Meteor pendente.
