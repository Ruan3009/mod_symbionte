# Patch scope — v1.6.94 → v1.6.95

O overlay incremental contém 23 arquivos de código, testes e documentação. Ele não inclui os OGGs porque todos os 3.674 arquivos foram comparados por SHA-256 com a fonte 1.6.94 e permaneceram byte a byte iguais.

Para reproduzir a fonte:
1. Extraia o ZIP completo da fonte 1.6.94.
2. Aplique o conteúdo do overlay na raiz, preservando os caminhos.
3. Execute `cd SymbioteSpider_BP`, depois `npm test` e `npm run check`.
4. Para instalar no Bedrock, use o arquivo `SymbioteSpider_v1.6.95.mcaddon`, não o overlay.

Overlay SHA-256: `4c9d2896ee3bc0346def9cb31aa8bea92bd61cdf3ebddc57f4de3435b705bfb3`.

Os binários .mcaddon/.mcpack e o ZIP-fonte completo são entregues como anexos desta conversa. Esta branch guarda os relatórios e escopo da release.
