# Changelog — Symbiote Spider 1.6.31 (Meteor Compatibility)

## Compatibilidade
- Continuação da 1.6.30, preservando UUIDs de pacotes e módulos.
- Mantidas as dependências `@minecraft/server` 1.17.0 e `@minecraft/server-ui` 1.3.0; engine mínima continua 1.21.60.
- A classificação não depende mais de `Dimension.getBiome()`, introduzido na Script API 2.3.0.

## Perfis ambientais
- Quando o runtime não oferece leitura de bioma, oito colunas em torno do impacto são amostradas, com até quatro blocos abaixo do topo por coluna.
- Os identificadores de blocos ajudam a distinguir floresta, selva/bambu, manguezal e áreas fúngicas.
- Bioma explícito, quando disponível, tem prioridade. Neve, areia, terracota, mycelium e lama mantêm prioridade sobre sinais de árvores.
- A amostragem é uma inferência local aproximada, não uma identificação exata do bioma.

## Desempenho
- Lotes de impacto: até 2 colunas em água, 4 em pântano/manguezal e 10 em terreno seco.
- Cache compartilhado na finalização evita reexaminar colunas para fumaça, fragmentos e nascimento de simbiontes.

## Verificação
- 77 testes Node.js aprovados; 0 falhas.
- 58 scripts JS/MJS e 33 JSONs validados.
- 147 referências/arquivos de voz, 144 PNGs e 147 OGGs conferidos.
- Os 312 arquivos de payload do RP foram comparados por hash e permaneceram idênticos à 1.6.30.
- Pacotes BP, RP, MCADDON e ZIP-fonte passaram em CRC e conferência de manifesto/dependências.

## Limitações
- Não foi executado Minecraft Bedrock Android nesta sessão.
- A fase 1 continua aberta até o teste real de impacto, persistência e desempenho em jogo.
- A fase 2 ainda não foi iniciada.
