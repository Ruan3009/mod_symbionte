# Patch 1.6.37 → 1.6.38

O patch está armazenado em quatro segmentos Base64 para permitir guardá-lo no repositório usando a API de arquivos de texto.

## Reconstrução em Linux/macOS/Termux

Na raiz deste repositório:

```bash
cat patches/v1.6.38_from_v1.6.37/part-00.b64 \
    patches/v1.6.38_from_v1.6.37/part-01.b64 \
    patches/v1.6.38_from_v1.6.37/part-02.b64 \
    patches/v1.6.38_from_v1.6.37/part-03.b64 > patch.b64

base64 -d patch.b64 > patch.gz
gzip -dc patch.gz > PATCH_v1.6.38_from_v1.6.37.patch
```

Aplique sobre uma cópia da fonte completa 1.6.37:

```bash
cd /caminho/da/fonte-1.6.37
patch -p1 < /caminho/PATCH_v1.6.38_from_v1.6.37.patch
cd SymbioteSpider_BP
npm test
npm run check
```

## Integridade esperada
- Base necessária: ZIP-fonte completo da versão 1.6.37.
- Partes Base64 recuperadas do GitHub: 4.000 + 4.000 + 4.000 + 3.292 = **15.292 caracteres**.
- Patch sem compressão: **51.073 bytes**; SHA-256 `678ae02774759fa419a2863bd45fe0977a254d9de54420ac52965a10961df879`.
- Patch gzip: **11.467 bytes**; SHA-256 `1083bd861fc780f0853da4600b9cbabbc09d66b6e0c0521b2d202b6db3322b44`.
- Patch aplicado e testado em cópia limpa: **497 arquivos** comparados, sem ausências, extras ou diferenças; 131 testes e checks passaram.

O patch contém o delta de código/testes/manifestos. Ele não substitui a fonte completa e não contém todos os recursos binários do Resource Pack. O MCADDON e o ZIP-fonte completos são distribuídos separadamente.
