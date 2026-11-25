# Patch incremental 1.6.40 → 1.6.41

Este patch atualiza a fonte completa da 1.6.40 para o protocolo de recuperação de payload por entidade da 1.6.41.

O arquivo binário `PATCH_v1.6.41_from_v1.6.40.patch.gz` é distribuído como artefato separado junto à release, não está hospedado como binário neste repositório GitHub. Ele deve ser aplicado sobre uma cópia de backup da fonte 1.6.40, na raiz que contém `SymbioteSpider_BP/` e `SymbioteSpider_RP/`.

Exemplo, após extrair o patch:
```bash
gzip -dc PATCH_v1.6.41_from_v1.6.40.patch.gz > PATCH_v1.6.41_from_v1.6.40.patch
patch -p1 --batch < PATCH_v1.6.41_from_v1.6.40.patch
```

Depois, execute `npm test` e `npm run check` em `SymbioteSpider_BP/`. Faça backup da fonte e do mundo antes de atualizar. O patch não é um pacote instalável e não substitui o MCADDON.
