# Symbiote Spider 1.6.32 — Bedrock 26.60 API Alignment

O addon agora declara min_engine_version 1.26.60 e usa as APIs estáveis @minecraft/server 2.11.0 e @minecraft/server-ui 2.3.0. O usuário informou estar usando Minecraft Mobile 1.26.66.1.

Dimension.getBiome(location) passou a ser a consulta principal para o bioma do meteoro. A análise por blocos próximos permanece como fallback para chunks indisponíveis.

A migração para Script API 2.x corrige Entity.isValid, que agora é propriedade booleana, e centraliza as verificações para que entidades removidas não sejam consideradas válidas por engano.

Verificações: 80 testes Node aprovados; 60 scripts JS/MJS; 33 JSON; 147 referências de voz; 144 PNGs e 147 OGGs íntegros. Os 309 arquivos de payload não documentais do Resource Pack seguem byte a byte idênticos à 1.6.31.

Não foi iniciado um mundo Minecraft Android nesta sessão. A fase 1 permanece em andamento até o teste de runtime.