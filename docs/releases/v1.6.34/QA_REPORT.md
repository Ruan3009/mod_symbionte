# QA — Symbiote Spider 1.6.34

## Ambiente
- Fonte 1.6.33 copiada para uma pasta limpa; atualização para 1.6.34 aplicada ali.
- Node.js local; Minecraft não foi executado.
- As dimensões, blocos, propriedades persistentes e callbacks da Script API foram simulados.

## Resultados
- npm test: **114 testes aprovados, 0 falhas**.
- npm run check: **66 arquivos JS/MJS** validados; **33 JSONs** parseados.
- @minecraft/server 2.11.0 e @minecraft/server-ui 2.3.0 estáveis.
- min_engine_version 1.26.60 nos dois pacotes; UUIDs e dependências preservados.
- 147/147 referências de voz conferidas.

## Cenários novos
- Persistência fail-closed: leitura temporariamente indisponível, gravação falha, scheduler falha, recuperação e preservação de dados antigos.
- Liberação de payload exige escavação central completa e piso meteórico colocado.
- Construção colocada no centro durante o evento impede a liberação.
- Callback de conclusão que lança exceção deixa o agendador em estado aborted.
- Orçamento da procura de água limita todas as leituras ao máximo configurado de 256.
- Integração importa meteor_events.js de verdade usando um módulo Script API falso e simula três mundos: impacto normal, falha do piso central, centro protegido.

## Integridade
- 330 arquivos do Resource Pack além de manifest.json idênticos, byte a byte, à 1.6.33.
- Nenhum modelo, geometria, textura, animação, controlador, item, diálogo ou áudio foi alterado.
- 147 OGGs decodificados pelo FFmpeg e 144 PNGs validados.
- Os pacotes finais foram abertos novamente, CRC testado e manifestos lidos de dentro dos arquivos.
- O patch 1.6.33 → 1.6.34 foi aplicado em cópia limpa: 458 arquivos comparados, sem diferenças.

## Não comprovado em runtime
- Inicialização real da Script API 2.11.0 no Bedrock Android 1.26.66.1.
- Dimension.getBiome, eventos de colocação/quebra e dynamic properties no motor real.
- Renderização de partículas/sons, comportamento em chunks descarregados, desempenho em celular e persistência após fechar/reabrir mundo.

## Estado
- Validação automatizada/estrutural: aprovada.
- Runtime Bedrock Android: pendente.
- Fase 1: em andamento.
- Fase 2: não iniciada.
