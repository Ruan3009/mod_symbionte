# Changelog — Symbiote Spider 1.6.32

## Alvo
- Minecraft mínimo: 1.26.60; o usuário informou o cliente 1.26.66.1.
- @minecraft/server 2.11.0 estável e @minecraft/server-ui 2.3.0 estável.
- BP/RP min_engine_version atualizado para 1.26.60; sem APIs beta.
- UUIDs de cabeçalho e módulos preservados; versão dos módulos: 1.6.32.

## Biomas e meteoros
- Dimension.getBiome(location) é a fonte primária para identificação do bioma.
- Inferência por terreno/vegetação continua como fallback se a leitura do chunk falhar.
- Perfis ambientais mantêm variação de partículas, pitch e paleta do impacto.

## Migração da Script API 2.x
- Helper central scripts/core/api_compat.js trata Entity.isValid como propriedade booleana.
- Verificações em main, control items, habilidades Venom, controle involuntário e ciclo de vida foram atualizadas.
- O helper também aceita doubles legados e falha fechado quando getter lança.
- Uso de world.afterEvents.entityHurt e eventos de item verificado contra a superfície estável 2.11.0.
- O código usa Dimension.playSound; não depende do World.playSound removido na API 2.0.

## Preservação
- 309 arquivos não documentais do RP permanecem idênticos byte a byte à 1.6.31.
- manifest.json foi atualizado e três documentos Markdown da versão foram adicionados ao RP.
- 147 OGG e 144 PNG verificados sem erro; nenhum modelo, textura, animação, controlador, item, habilidade, diálogo ou áudio foi alterado.

## Testes
- npm test: 80 aprovados, 0 falhas.
- npm run check: 60 JS/MJS, 33 JSON, dependências, UUIDs e 147 caminhos de voz verificados.
- CRC dos packs BP/RP, MCADDON e ZIP-fonte verificado.
- Patch 1.6.31 → 1.6.32 aplicado em cópia limpa; 434 arquivos resultantes comparados byte a byte com a fonte 1.6.32.

## Limitações
- Não foi iniciado um mundo Minecraft Bedrock Android nesta sessão.
- Compatibilidade estática do manifesto/API não substitui teste real no dispositivo.
- Fase 1 permanece em andamento; fase 2 não iniciada.