# Symbiote Spider 1.6.46 — instalação e resumo

## Instalação
1. Faça backup do mundo antes de atualizar.
2. Importe `SymbioteSpider_v1.6.46_BiologicalFeeding.mcaddon` no Minecraft Bedrock.
3. Ative o Behavior Pack e o Resource Pack correspondentes no mundo.
4. Não remova manualmente núcleos existentes durante a atualização.

## Alimentar o núcleo
Durante a incubação, segure um **Fragmento de meteoro** (`ss:meteor_fragment`) e interaja com `ss:meteor_core_block` — botão direito no PC ou toque no celular.

Cada fragmento acrescenta 8 pontos à reserva nutritiva, até 40. A gosma recebe energia inicial de 65 + reserva, limitada a 100. Alimentar não adianta o nascimento, não muda a taxa de incubação e não reduz a ruptura.

Com a mão vazia ou outro item, a interação mostra a análise normal do núcleo, incluindo a reserva e a energia estimada ao nascer. Fragmentos não são aceitos após a etapa `ready` ou durante a liberação.

## O que a versão contém
- Núcleo persistente em bloco, com tick nativo e análise direta.
- Incubação influenciada por bioma, água e fontes de calor adjacentes.
- Texturas por estágio e sequência de ruptura de aproximadamente três segundos.
- Alimentação biológica persistente e transferência da reserva para a energia da gosma.
- Compatibilidade com entidades-núcleo antigas `ss:meteor_core`.

## Validação
187 testes automatizados Node passaram e `npm run check` aprovou sintaxe, JSONs, manifests, dependências e áudio. Esses testes usam mocks; não substituem teste dentro do Bedrock. Esta versão **não foi executada no Minecraft Android** nesta sessão.
