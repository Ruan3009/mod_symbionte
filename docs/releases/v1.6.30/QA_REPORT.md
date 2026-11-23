# Relatório de QA — Symbiote Spider 1.6.30

## Proveniência
- Base imediata: fonte Symbiote Spider 1.6.29 Meteor Evolution, construída a partir da 1.6.28 Control & Playability enviada pelo usuário.
- As alterações desta versão ficam no sistema de meteoros, proteção de construção, diagnóstico, testes e manifestos/metadata de versão.
- UUIDs de cabeçalho e módulos dos pacotes BP/RP foram preservados.

## Testes automatizados
- `npm test`: **70 aprovados, 0 falhas**, executados em Node.js fora do Minecraft.
- A suíte mantém testes anteriores de itens de controle, habilidades do Venom, decisão/autonomia, vínculos, identidade separada da gosma e do Venom humanoide, modelo, geometria e 57 canais de animação.
- Novos testes cobrem: eventos de colocação/quebra e persistência; revalidação do local; perfis ambientais; geração em lotes; armazenamento e indexação das colunas; migração do formato legado; segurança de troncos; classificação de água, vegetação e terreno; análise de terreno submerso; liberação da gosma somente em superfície seca.

## Verificação estrutural
- `npm run check`: **58 arquivos JavaScript/MJS** passaram na verificação de sintaxe e de imports locais.
- **33 arquivos JSON** foram parseados sem erro.
- Manifestos BP/RP, UUIDs, versões dos módulos e dependências recíprocas conferidos em 1.6.30.
- Manifesto de voz, definições sonoras e caminhos: **147/147** conferidos.

## Integridade de mídia e preservação de recursos
- A comparação por SHA-256 confirmou que os **310 arquivos de payload do RP** (conteúdo de runtime, excluindo manifesto e documentos) são byte a byte idênticos à base 1.6.29. Não houve arquivos de payload adicionados, removidos ou alterados.
- Os **147 arquivos OGG** foram decodificados pelo FFmpeg sem erro e os **144 arquivos PNG** passaram pela validação de integridade do Pillow.
- Não foram introduzidos novos modelos, texturas, animações ou arquivos de áudio nesta fase.

## Testes de pacote
- Os dois `.mcpack`, o `.mcaddon` e o ZIP-fonte são verificados por CRC após a geração.
- Os manifestos são reabertos de dentro dos pacotes para conferir versões, UUIDs e dependências.
- Os checksums SHA-256 são gerados para os arquivos distribuíveis.

## Limitações de runtime
- **Não foi executado um mundo Minecraft Bedrock Android nesta sessão.** Os testes automatizados não comprovam a execução real da Script API, o comportamento de partículas/sons, o desempenho em celular ou a persistência após fechar/reabrir o mundo.
- Precisam de confirmação em jogo: registro dos eventos `playerPlaceBlock`/`playerBreakBlock`, gravação/leitura das dynamic properties, seleção em biomas variados, efeitos no leito e superfície aquática, geração em lotes e comportamento quando um chunk deixa de estar carregado.
- Construções antigas formadas por blocos naturais podem não ser reconhecidas retroativamente. Comandos e ferramentas externas podem não gerar os eventos usados pela marcação.
- A proteção persistente conserva até 1.000 colunas X/Z e até 30.000 caracteres; excedentes podem descartar as marcas mais antigas.
- A análise aquática tem limite vertical de 128 blocos; a gosma não é liberada submersa e exige uma superfície seca segura próxima.

## Correção do relatório 1.6.29
- O relatório QA anterior dizia 61 testes aprovados; o total registrado pela execução da suíte 1.6.29 era **60 aprovados**. A cópia histórica do relatório incluída nesta fonte foi corrigida para refletir o total real.

## Situação
- Validação automatizada/estrutural: aprovada.
- Validação dentro do Bedrock Android: pendente.
- Fase 1: ainda não encerrada até a confirmação de runtime.
- Fase 2 (incubação persistente do núcleo): não iniciada.
