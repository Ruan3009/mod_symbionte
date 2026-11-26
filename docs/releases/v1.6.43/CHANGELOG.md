# Symbiote Spider 1.6.43 — Meteor Core Incubation

Primeira implementação funcional da fase 2. A fase 1 foi fechada no nível de implementação; testes no Bedrock real foram transferidos para uma pendência externa não bloqueadora.

## Mudança principal
- Novos impactos criam a entidade ss:meteor_core no lugar de liberar gosmas imediatamente.
- Núcleos são entidades persistentes e visualmente compactadas, separadas da gosma autônoma ss:symbiote.
- Cada núcleo guarda ID, perfil, estado pretendido, ambiente, progresso, tempo requerido e etapa da liberação.
- Etapas: sealed → awakening → active → ready → released.
- Incubação-base: 6.000 ticks (cerca de cinco minutos a 20 ticks por segundo).
- Modificadores iniciais de velocidade por ambiente: nether/deserto/selva mais rápidos; frozen/aquatic/wetland mais lentos; outros ambientes têm taxas próprias ou neutras.
- Progresso avança enquanto o núcleo está carregado e o ciclo de script o processa. Descarregar a região pausa; o progresso salvo continua após recarregar/reiniciar, sem avanço offline.
- /scriptevent ss:investigate agora mostra estágio, progresso, espécie prevista e estado da liberação do núcleo.

## Liberação segura
- O núcleo grava attempted antes de tentar criar a gosma.
- A gosma recebe identidade, estado de componente, espécie visual e metadados do núcleo.
- Uma tag exclusiva derivada do núcleo serve para reconhecer a gosma criada se o checkpoint final falhar.
- Uma tentativa sem confirmação vira uncertain; o núcleo não cria uma segunda gosma às cegas.
- Se a inicialização da gosma falhar, ela é removida quando possível e o núcleo é mantido como incerto.

## Compatibilidade
- Diários antigos de 1.6.41/1.6.42 com payload symbiote continuam aceitos pelo protocolo antigo.
- Novos impactos usam o tipo de payload core.
- UUIDs BP/RP preservados; versões de módulos atualizadas a 1.6.43.

## Testes
- npm test: 167 aprovados, 0 falhas.
- npm run check: 70 arquivos JS/MJS, 35 JSONs, 147/147 caminhos de áudio.
- 16 novos testes cobrindo taxa, etapas, pausa, liberação, idempotência, dados inválidos, falha de inicialização e compatibilidade de payload legado.
- Patch aplicado sobre cópia limpa da 1.6.42: 559 arquivos comparados, zero ausentes, extras ou diferentes. Testes e check repetidos na cópia reconstruída.

## Preservação e limitações
- O Resource Pack recebeu um novo client entity para o núcleo e atualização do manifesto. Os 331 arquivos anteriores foram preservados; somente o manifesto antigo mudou e entity/meteor_core.entity.json foi adicionado.
- A representação visual atual reutiliza provisoriamente a geometria compacta da gosma existente; ela poderá ser refinada posteriormente com os modelos de referência.
- Não houve execução dentro do Minecraft Bedrock Android 1.26.66.1. Os testes usam mocks; persistência real, chunk unload/reload, aparência e desempenho ainda precisam de validação in-game.
