# Patch incremental 1.6.41 → 1.6.42

Este patch atualiza a fonte completa da 1.6.41 com a correção do estado de componente, inicialização verificada da gosma e migração de estados legados.

O patch binário gzip é armazenado nos arquivos `part-00.b64`, `part-01.b64` etc. Para reconstruir o arquivo na raiz desta pasta:

```bash
cat part-*.b64 | base64 -d > PATCH_v1.6.42_from_v1.6.41.patch.gz
gzip -dc PATCH_v1.6.42_from_v1.6.41.patch.gz > PATCH_v1.6.42_from_v1.6.41.patch
```

Aplique na raiz da fonte 1.6.41, após fazer backup:

```bash
patch -p1 --batch < PATCH_v1.6.42_from_v1.6.41.patch
cd SymbioteSpider_BP
npm test
npm run check
```

O patch não é instalável; para instalar use o MCADDON. Faça backup do mundo antes de atualizar.
