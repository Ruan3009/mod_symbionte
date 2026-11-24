# Symbiote Spider 1.6.34 — Meteor Integrity & Failure Safety

## Base e compatibilidade
- Continuação direta da 1.6.33 — Meteor Stability & Simulation.
- Minecraft mínimo declarado: 1.26.60.
- APIs estáveis: @minecraft/server 2.11.0 e @minecraft/server-ui 2.3.0.
- UUIDs de cabeçalho, módulos e dependências preservados; BP/RP atualizados para 1.6.34.

## Segurança da persistência de construções
- Uma falha de leitura das marcas não vira lista vazia nem sobrescreve dados anteriores.
- Falha de gravação mantém proteção em memória e bloqueia impacto até a persistência se recuperar.
- Testes simulam falha de leitura, falha de gravação, falha de agendamento e recuperação.

## Integridade do impacto
- Fragmentos e simbiontes só são liberados se a coluna central atingir a profundidade completa e receber o piso meteórico.
- Uma construção marcada no centro, falha do lote ou piso central incompleto cancela a liberação do payload.
- Se chunk/mundo impedir uma operação durante o processamento, o terreno pode ficar parcialmente alterado, mas nenhum simbionte é liberado como se a cratera estivesse completa.
- Falha do callback final marca o lote como aborted, não completed.

## Limite de leitura da água
- Detecção decorativa de água limitada a 256 leituras síncronas totais, contando topo e leitura sob copas.
- Serve apenas para efeitos de vapor; não aprova nem reprova a segurança do terreno.

## Simulação integrada
- Módulo real meteor_events.js importado com uma implementação falsa de @minecraft/server.
- Três cenários: impacto válido libera fragmentos e gosma; falha do piso central impede payload; construção marcada no centro cancela antes de alterar o bloco.

## Verificações
- npm test: 114 testes aprovados, 0 falhas.
- npm run check: 66 JS/MJS, 33 JSONs; UUIDs, dependências e Script API estável conferidos.
- 147/147 caminhos de áudio; 147 OGGs e 144 PNGs validados.
- 330 arquivos do RP além de manifest.json byte a byte idênticos à 1.6.33.
- Pacotes BP, RP, MCADDON e ZIP-fonte passaram CRC/manifestos internos.

## Limitações
- Simulações Node usam blocos, eventos, armazenamento e scheduler falsos; não são execução do Minecraft Bedrock Mobile 1.26.66.1.
- Uma falha durante a geração pode deixar terreno parcialmente alterado; a liberação biológica é cancelada.
- Construções antigas não marcadas, especialmente blocos naturais, ainda exigem cautela.
- Fase 1 permanece em andamento; fase 2 não foi iniciada.
