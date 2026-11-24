# Patch de atualização — 1.6.34 → 1.6.35

Os arquivos part-00.b64, part-01.b64 e part-02.b64 armazenam em Base64 o patch gzip completo, dividido em segmentos de texto.

No Linux/macOS/Termux, na raiz deste repositório:

```bash
cat part-00.b64 part-01.b64 part-02.b64 > patch.b64
base64 -d patch.b64 > patch.gz
gzip -dc patch.gz > v1.6.35.patch
```

Aplique em uma cópia limpa da fonte completa 1.6.34:

```bash
cd /caminho/da/fonte-1.6.34
patch -p1 < /caminho/para/v1.6.35.patch
cd SymbioteSpider_BP
npm test
npm run check
```

Integridade esperada:
- Base: ZIP-fonte completo da 1.6.34.
- Patch gzip SHA-256: 45907b72b3a93983a8d16f2b1ffd66816df9f4c591cfe27c457351075be6d662.
- Patch descompactado SHA-256: b8136187d64568ff612141dc49fa2196c5b5d5adc66a40cf8030ad0a574e8141.
- Aplicação testada numa cópia limpa: 468 arquivos comparados, sem ausências, extras ou diferenças.

Este patch não substitui a fonte completa nem contém mídia/recursos binários do Resource Pack. O ZIP-fonte e o MCADDON continuam sendo distribuídos separadamente.
