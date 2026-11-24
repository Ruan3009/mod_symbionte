# Patch 1.6.36 → 1.6.37

A atualização está arquivada como seis segmentos Base64 para contornar o limite de tamanho de um arquivo de texto no conector GitHub.

## Reconstrução em Linux/macOS/Termux

Na raiz deste repositório:

```bash
cat patches/v1.6.37_from_v1.6.36/part-00.b64 \
    patches/v1.6.37_from_v1.6.36/part-01.b64 \
    patches/v1.6.37_from_v1.6.36/part-02.b64 \
    patches/v1.6.37_from_v1.6.36/part-03.b64 \
    patches/v1.6.37_from_v1.6.36/part-04.b64 \
    patches/v1.6.37_from_v1.6.36/part-05.b64 > patch.b64

base64 -d patch.b64 > patch.gz
gzip -dc patch.gz > PATCH_v1.6.37_from_v1.6.36.patch
```

Aplique em uma cópia da fonte completa 1.6.36:

```bash
cd /caminho/da/fonte-1.6.36
patch -p1 < /caminho/PATCH_v1.6.37_from_v1.6.36.patch
cd SymbioteSpider_BP
npm test
npm run check
```

## Integridade
- Base necessária: ZIP-fonte completo da versão 1.6.36.
- Base64 total armazenado: 21.904 caracteres em seis partes (5 × 4.000 + 1.904).
- Patch sem compressão: 114.164 bytes; SHA-256 `0fcbb39f98454b558576d0f74fccb7ebc803cfe06ef7ca60acc39600d68e2d6c`.
- Patch gzip: 16.426 bytes; SHA-256 `5ed475f82ab879e9aafda5d4db105a5729983e9ce4b3b4f69f40d4c51e217693`.
- Patch aplicado e testado em cópia limpa; 489 arquivos comparados, sem ausências, extras ou diferenças. `npm test` e `npm run check` passaram na cópia reconstruída.

Este patch contém somente o delta de oito arquivos de código/manifesto/teste; não substitui a fonte completa e não contém todos os arquivos binários do Resource Pack. O ZIP-fonte e o MCADDON completos devem continuar guardados separadamente.
