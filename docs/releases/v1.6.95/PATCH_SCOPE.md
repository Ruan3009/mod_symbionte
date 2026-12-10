# Patch scope — v1.6.94 → v1.6.95

O overlay incremental contém 26 arquivos de código, testes e documentação. Inclui o ajuste final para que o teste do Comunicador toque a gravação aprovada `venom_selected_take2_protect_01` (“Fique atrás de mim.”). Ele não inclui OGGs porque todos os 3.674 arquivos foram comparados por SHA-256 com a fonte 1.6.94 e permaneceram byte a byte iguais.

Para reproduzir a fonte:
1. Extraia o ZIP completo da fonte 1.6.94.
2. Aplique o conteúdo do overlay na raiz, preservando os caminhos.
3. Execute `cd SymbioteSpider_BP`, depois `npm test` e `npm run check`.
4. Para instalar no Bedrock, use `SymbioteSpider_v1.6.95.mcaddon`, não o overlay.

Overlay SHA-256: `b64bc122ee98c334e44cf22e18d744399b37db0b560abc56457a4684d8de7f43`.

Os binários `.mcaddon`/`.mcpack` e o ZIP-fonte completo são entregues como anexos desta conversa. Esta branch guarda os relatórios e o escopo da release.