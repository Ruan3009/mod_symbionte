# Symbiote Spider 1.6.44 — Núcleo interativo

A versão 1.6.44 muda o núcleo do meteoro para um bloco real com dados próprios. A gosma só aparece depois que a incubação amadurece.

## Como investigar
- **PC:** mire no núcleo e clique com o botão direito do mouse.
- **Celular:** toque diretamente no bloco.

A análise mostra a espécie prevista, o estado biológico, a etapa de incubação, a porcentagem e o ambiente. Ela não acelera o nascimento e não consome itens. Há um intervalo de dois segundos para evitar mensagens repetidas.

O comando `/scriptevent ss:investigate` continua como diagnóstico geral; não é necessário para analisar o núcleo.

## Ciclo
O núcleo aparece selado, desperta, fica ativo e amadurece. O bloco salva o progresso individualmente e recebe um tick nativo a cada 20 ticks de jogo. Ao atingir o estágio pronto, gera a entidade livre `ss:symbiote` com o estado e espécie previstos; se a liberação não puder ser confirmada, não cria uma segunda gosma às cegas.

Núcleos antigos da 1.6.43, que eram entidades, continuam compatíveis. Faça backup do mundo antes de atualizar.

## Validação
175 testes automatizados passaram; 70 scripts, 37 JSONs e 147 referências de áudio passaram na checagem. A atualização incremental foi aplicada sobre uma cópia limpa da 1.6.43 e reproduziu a fonte final. Teste no Minecraft Bedrock real ainda não foi feito.
