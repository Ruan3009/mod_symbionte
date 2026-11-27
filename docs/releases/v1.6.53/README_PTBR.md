# Symbiote Spider 1.6.53 — instalação

1. Faça backup do mundo.
2. Importe o arquivo .mcaddon completo.
3. Ative Behavior Pack e Resource Pack no mundo.

A recuperação agora tolera interrupções no meio da restauração. O marcador `ss:core_restore_pending` permite retomar a operação pelo snapshot; falhas de escrita tentam devolver a posição para ar e mantêm o snapshot para retry. Dados desconhecidos, contraditórios ou estados terminais são recusados.

235 testes Node passaram. A versão não foi executada dentro do Minecraft Android nesta sessão; mocks não substituem testes in-game.
