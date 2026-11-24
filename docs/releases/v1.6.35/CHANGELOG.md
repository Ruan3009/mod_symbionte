# Changelog — Symbiote Spider 1.6.35 — Meteor Simulation Coverage

## Escopo
- Continuação direta da 1.6.34; nenhuma mudança nas mecânicas, modelos ou recursos do jogo.
- Versões BP/RP e package.json atualizadas para 1.6.35.
- Minecraft mínimo 1.26.60; APIs estáveis @minecraft/server 2.11.0 e @minecraft/server-ui 2.3.0.
- UUIDs de pacotes, módulos e dependências mantidos.

## Nova cobertura de integração
- O módulo real meteor_events.js é executado com uma implementação simulada da Script API 2.11.0.
- Falha de leitura de ss:meteor_build_marks: impacto bloqueado sem alterar terreno; depois da recuperação, impacto pode prosseguir.
- Falha de gravação da marca de construção: impactos permanecem bloqueados até a gravação funcionar; depois da recuperação, o impacto prossegue sem apagar marcas anteriores.
- Falha do scheduler ao agendar um lote posterior: a operação é abortada e não libera fragmentos ou simbiontes.
- Cenários anteriores continuam cobrindo impacto normal, falha do piso central e construção marcada no ponto de impacto.

## Testes
- npm test: 117 aprovados, 0 falhas.
- npm run check: 66 JavaScript/MJS, 33 JSONs, manifestos, UUIDs, dependências e 147 referências de áudio conferidos.
- 147 OGGs e 144 PNGs íntegros.
- 330 arquivos de conteúdo do Resource Pack, excluindo manifest.json, idênticos byte a byte à 1.6.34.
- Pacotes BP, RP e MCADDON reabertos e verificados por CRC; patch aplicado sobre fonte limpa.

## Limitações
- A API do Minecraft é simulada em Node; não é execução do Bedrock Android.
- O telefone do usuário está temporariamente indisponível; teste real permanece pendente.
- Fase 1 continua em andamento; fase 2 não iniciada.
