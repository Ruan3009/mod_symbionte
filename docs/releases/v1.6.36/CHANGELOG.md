# Symbiote Spider 1.6.36 — Build Protection Capacity Lock

A atualização removeu o descarte silencioso das marcações antigas de construções. Ao ultrapassar os limites de 1.000 colunas ou 30.000 caracteres, o addon agora grava uma trava persistente e bloqueia globalmente todos os meteoros. JSON corrompido ou dados acima da capacidade também deixam o armazenamento fail-closed, sem sobrescrever dados anteriores.

A tela de diagnóstico mostra o motivo da trava e se ela foi persistida. A trava permanece até uma manutenção/auditoria explícita, pois o addon não consegue inferir que todas as construções não registradas foram removidas.

**Testes:** 125/125 aprovados; 66 JS/MJS; 33 JSONs; 330 arquivos do RP byte a byte idênticos à 1.6.35, excluindo apenas o manifesto principal; o RP contém 331 arquivos no total; 147 OGGs e 144 PNGs íntegros. Não foi executado Minecraft Android nesta sessão.
