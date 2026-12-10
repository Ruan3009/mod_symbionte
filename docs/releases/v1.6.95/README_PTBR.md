# Symbiote Spider 1.6.95 — segurança de meteoros e correção do playback de Venom

Esta atualização é baseada diretamente no ZIP-fonte completo 1.6.94 enviado pelo usuário.

## Segurança de meteoros

O registro antigo de blocos colocados/quebrados pelo jogador foi desativado. As propriedades legadas `ss:meteor_build_marks` e `ss:meteor_build_marks_overflow` são ignoradas.

A regra ativa usa uma exclusão horizontal de 40 blocos ao redor de cada jogador na mesma dimensão. O centro precisa ficar além de 40 blocos acrescidos do raio da cratera e da extensão dos destroços, garantindo 40 blocos livres até a borda externa. A seleção, o início, cada etapa da escavação e a finalização revalidam a distância. Se alguém se aproximar, o diário pausa antes da próxima edição e pode ser retomado quando a área estiver segura.

Limite assumido: é uma proteção perto de jogadores presentes no mundo, não uma proteção permanente de estruturas abandonadas. Construções a mais de 40 blocos de todos os jogadores atuais podem ser atingidas. A análise separada de árvores naturais continua evitando a escavação de troncos reconhecidos.

## Voz

A biblioteca contém 3.674 OGGs: oito gravações reais da voz ElevenLabs take 2 aprovada e 3.666 clipes legados eSpeak. As oito gravações aprovadas são reproduzidas no pitch e volume originais. O teste do Comunicador agora toca diretamente “Fique atrás de mim.”, uma das oito gravações reais. Os 3.666 clipes legados ainda não foram convertidos.

O catálogo legado tem 653.140 caracteres. Uma estimativa feita sem gerar áudio apontou aproximadamente 646.192 créditos / US$ 64,62 para a conversão integral. O valor é aproximado; nenhuma geração em lote foi iniciada ou cobrada nesta versão.

## Validação

- 665 testes automatizados aprovados, zero falhas.
- `npm run check` aprovado.
- 130 arquivos JavaScript/MJS, 42 JSONs, manifests e dependências verificados.
- 3.674/3.674 eventos e arquivos OGG conferidos.
- O cliente Minecraft Android ainda precisa de teste direto para confirmar reprodução audível, comportamento visual e física.