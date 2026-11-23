# Patch de atualização — 1.6.31 → 1.6.32

Esta pasta armazena o patch binário gzip como cinco partes de texto Base64, para permitir persistência no repositório por meio da API de arquivos.

## Reconstruir o patch

No Linux/macOS/Termux, a partir da raiz do repositório:

```bash
cat part-00.b64 part-01.b64 part-02.b64 part-03.b64 part-04.b64 > patch.b64
base64 -d patch.b64 > patch.gz
gzip -dc patch.gz > v1.6.32.patch
```

Use uma cópia limpa da fonte completa 1.6.31 e aplique:

```bash
cd /caminho/da/fonte-1.6.31
patch -p1 < /caminho/para/v1.6.32.patch
cd SymbioteSpider_BP
npm test
npm run check
```

## Integridade esperada
- Base necessária: fonte completa Symbiote Spider 1.6.31.
- Patch gzip SHA-256: `40369921848ba2477d564b75979a5ff1172c3aaa3bb156733c8fbd778ad67b66`.
- Patch descompactado SHA-256: `973cae1f28465076f687c89259310209023cc6eea1b06359e22cbefe5c8e89da`.
- Patch contém o delta exato de oito arquivos. Aplicado sobre cópia limpa da fonte 1.6.31, a árvore resultante foi comparada com a fonte 1.6.32: 434 arquivos, sem diferença.

## Limitação importante
Este patch não é o código-fonte completo nem um backup integral do addon. Ele não inclui o RP de mídia, modelos, texturas, geometrias ou áudios. O arquivo .mcaddon e o ZIP-fonte completos precisam permanecer salvos separadamente pelo usuário ou ser publicados em uma hospedagem de binários/release asset.