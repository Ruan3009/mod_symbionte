# Symbiote Spider 1.6.46 — Biological Feeding & Nutrient Reserve

Continuação da fase 2. O núcleo passa a assimilar fragmentos de meteoro como reserva nutritiva para a gosma que nascerá dele.

## Alimentação do núcleo
- Interagir com `ss:meteor_core_block` segurando `ss:meteor_fragment` oferece um fragmento ao núcleo.
- Cada fragmento acrescenta 8 pontos à propriedade persistente `ss:core_nutrient_reserve`.
- A reserva é limitada a 40 pontos; são necessários no máximo cinco fragmentos.
- Ao nascer, a gosma recebe `ss:energy = min(100, 65 + reserva)`. Sem alimentação, nasce com 65; com reserva cheia, nasce com 100.
- A alimentação não altera o progresso de incubação, a taxa ambiental nem os 60 ticks (aprox. 3 segundos) da sequência de ruptura.
- Núcleos `ready`, `rupturing`, `released` ou `uncertain` recusam fragmentos; o item não é consumido.
- Com a mão vazia ou outro item, o clique/toque continua exibindo a análise. A análise agora mostra reserva e energia de nascimento estimada.
- Cooldown de 10 ticks por jogador/núcleo para evitar consumo repetido ao manter o botão pressionado.
- A atualização da reserva e o consumo do inventário são verificados. Em erro, a reserva é revertida; se a reconciliação não puder ser confirmada, o núcleo passa para `uncertain`.

## Preservação
- Compatibilidade com entidades-núcleo legadas `ss:meteor_core` mantida.
- Incubação ambiental, texturas por estágio, ruptura, índice de blocos e proteção contra duplicatas preservados.
- Geometria e texturas da 1.6.45 preservadas sem alterações nesta versão. A malha 3D da referência visual ainda não foi integrada.
- 147 arquivos OGG mantidos byte a byte.

## Testes e limites
- `npm test`: **187 aprovados, 0 falhas**.
- `npm run check`: **70 arquivos JS/MJS**, **37 JSONs**, manifests/dependências, 147/147 referências de áudio verificados.
- Testes Node usam mocks. Não houve execução no Minecraft Bedrock Android nesta sessão; comportamento real da interação, inventário, persistência, efeitos e desempenho ainda precisa de validação in-game.

## Estado
Fase 2 continua em andamento. A alimentação biológica está implementada no código e coberta por mocks; não declara validação dentro do jogo nem conclusão da fase.
