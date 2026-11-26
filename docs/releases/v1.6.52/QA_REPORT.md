# QA — Symbiote Spider 1.6.52

- `npm test`: **227 aprovados, 0 falhas**.
- `npm run check`: **72 JavaScript/MJS**, **38 JSONs**, manifests/dependências estáveis 2.11.0/2.3.0 e 147/147 referências de áudio.
- Cobertura nova: vários órfãos e ordenação por distância; campos exibidos; restauração pelo ID escolhido sem afetar outros; revalidação quando a posição muda; limite rígido de 48 blocos e modo Criativo.
- Fonte 1.6.51: 661 arquivos; fonte 1.6.52: 681 arquivos.
- Overlay: 31 caminhos (20 novos, 11 modificados, zero removidos); aplicação numa cópia limpa reproduziu exatamente os 681 arquivos.
- BP/RP dentro do MCADDON correspondem byte a byte aos packs separados; OGGs 147/147 preservados.

## Limitações
Minecraft Bedrock Android 1.26.66.1 não foi executado. Mocks não comprovam formulário real, persistência após reinício/chunk unload, colisão, renderização, multiplayer ou desempenho Android.
