# Changelog — Symbiote Spider 1.6.30 (Meteor Safety)

## Base e compatibilidade
- Continuação direta da 1.6.29 Meteor Evolution, com a 1.6.28 Control & Playability como origem da linha de trabalho.
- UUIDs do cabeçalho e módulos de BP/RP preservados.
- Manifestos BP/RP, módulos e dependências recíprocas atualizados para 1.6.30.
- Dependências Script API mantidas em `@minecraft/server` 1.17.0 e `@minecraft/server-ui` 1.3.0.

## Proteção de construções
- Marcas de colocação compactadas por coluna X/Z, com intervalo vertical mínimo/máximo.
- Capacidade ampliada de 500 posições individuais para até 1.000 colunas compactadas, sujeita ao limite de 30.000 caracteres persistidos.
- Migração automática a partir do formato compacto de 1.6.29 `[dimension, x, y, z]` e suporte ao formato legado de objeto.
- Índice de coluna reutilizado tanto pela consulta de proteção quanto pelos eventos de colocação/quebra, eliminando a busca linear a cada bloco colocado.
- Quebras na borda do intervalo reduzem a marca; quebras internas mantêm a proteção de modo conservador.
- Diagnóstico ampliado para distinguir leitura do armazenamento, sucesso da última persistência e registro individual dos eventos de colocação e quebra.

## Terreno e eventos
- Colunas com tronco e folhagem identificados são excluídas do centro e da escavação do impacto.
- A limpeza de vegetação nunca transforma troncos em ar.
- Blocos desconhecidos, colunas descarregadas e superfícies que não atendem à lista de terreno natural são recusados.
- A geração da cratera continua em lotes distribuídos por ticks.
- Avisos e trajetória visual de impactos submersos usam a superfície da água; a cratera continua no leito e mantém a coluna de água acima dela.
- Fragmentos de impactos submersos são exibidos acima da água. A gosma só é liberada em superfície seca e segura próxima; nenhum comportamento de nado foi inventado.

## Correção de apresentação
- As coordenadas informadas no aviso de queda agora correspondem à altura visual da trajetória em impactos aquáticos, não à altura do leito.

## Preservação de conteúdo
- Modelos, geometrias, texturas, animações, controladores, itens, habilidades, diálogos e áudio do RP foram preservados.
- 147 arquivos de voz e caminhos de definição sonora permanecem alinhados.

## Verificações automatizadas
- `npm test`: 70 testes aprovados, 0 falhas.
- `npm run check`: 58 arquivos JavaScript/MJS verificados quanto à sintaxe; 33 JSONs parseados; imports locais, manifestos, UUIDs, dependências e 147 referências de áudio conferidos.
- Verificações de pacote/CRC e comparação dos recursos do RP executadas separadamente antes da distribuição.

## Limitações
- Não houve execução dentro do Minecraft Bedrock Android nesta sessão.
- Construções antigas com terra/pedra/areia naturais podem não ter marcas históricas.
- As marcas são limitadas a 1.000 colunas e 30.000 caracteres; comandos e ferramentas externas podem não gerar eventos de colocação.
- A procura do leito aquático é limitada a 128 blocos; gosma não é liberada em oceano sem uma superfície seca segura próxima.
- A fase 1 permanece pendente de validação em jogo; incubação do núcleo (fase 2) não foi iniciada nesta entrega.
