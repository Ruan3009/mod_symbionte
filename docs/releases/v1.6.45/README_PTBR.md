# Symbiote Spider 1.6.45 — Núcleo ambiental e ruptura

A 1.6.45 continua desenvolvendo a fase 2. O núcleo acompanha o ambiente durante a incubação e apresenta uma etapa de ruptura antes de liberar a gosma livre `ss:symbiote`.

## Como investigar
- **PC:** mire no núcleo e clique com o botão direito.
- **Celular:** toque diretamente no bloco.

A análise mostra o perfil e estado previstos, estágio, porcentagem, bioma, água e calor próximos, luminosidade e ritmo atual. Investigar não consome item nem acelera a incubação.

## Como o ambiente influencia
Água líquida adjacente desacelera o desenvolvimento (×0,65). Uma fonte de calor ativa adjacente acelera moderadamente (×1,12). O modificador do bioma continua ativo. O nível de luz é exibido, mas ainda não modifica o processo. A amostragem acontece enquanto o chunk está carregado.

## Como nasce a gosma
O núcleo conserva a mesma forma cúbica e as texturas mudam por estágio, com fissuras e brilho progressivos. Ao chegar a 100%, fica pronto, começa a romper e aguarda cerca de três segundos antes de liberar `ss:symbiote`. A gosma não aparece antes do fim dessa sequência.

Núcleos antigos da 1.6.43 continuam compatíveis. Faça backup do mundo antes de atualizar.

## Validação
**180 testes automatizados passaram**, 70 arquivos JS/MJS e 37 JSONs passaram na checagem, e 147/147 referências de áudio continuam corretas. Os testes usam mocks; esta versão ainda não foi executada dentro do Minecraft Bedrock real.

## Nota sobre o modelo
A textura e os estágios do núcleo foram refinados, mas o bloco ainda usa geometria cúbica padrão e textura 16×16. A malha 3D da referência compartilhada não está incorporada nesta versão.
