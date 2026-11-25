# Patch incremental 1.6.39 → 1.6.40

Este patch contém as diferenças textuais da fonte completa 1.6.39 para 1.6.40. Ele não substitui o MCADDON nem carrega recursos binários do Resource Pack.

## Reconstrução do patch compactado
Na raiz do repositório, concatene os arquivos `part-00.b64` até `part-09.b64`, decodifique Base64 e descompacte com gzip:

```bash
cat patches/v1.6.40_from_v1.6.39/part-*.b64 > patch.gz.b64
base64 -d patch.gz.b64 > patch.gz
gzip -dc patch.gz > PATCH_v1.6.40_from_v1.6.39.patch
```

## Aplicação
1. Extraia `SymbioteSpider_Source_v1.6.39_CraterColumnIntegrity.zip`.
2. Copie `PATCH_v1.6.40_from_v1.6.39.patch` para a raiz extraída.
3. Execute `patch -p1 < PATCH_v1.6.40_from_v1.6.39.patch`.
4. Execute `npm test` e `npm run check` dentro de `SymbioteSpider_BP/`.

## Validação do patch
O patch foi aplicado sobre uma cópia limpa da fonte 1.6.39. A árvore reconstruída teve **520 arquivos** comparados com a fonte 1.6.40: zero ausências, zero extras e zero diferenças. A cópia reconstruída também passou nos **138 testes** e em `npm run check`.

- Gzip: 29.311 bytes; SHA-256 `c3875c361780dc13f72aca6f292b4d00619d381ad39aa6a14b8511961af89029`.
- Base64: 39.084 caracteres; SHA-256 `debf1591b55212dc3c92f8b72c38f9926051e6db10db22dd10602cdcd8442202`.
- Patch sem compressão: 134.033 bytes; SHA-256 `597850311f23202db30c6231404c85c0b96e3bf0b3bf3c7a7002c144cbe12166`.

A distribuição binária instalável continua sendo `SymbioteSpider_v1.6.40_PersistentImpactRecovery.mcaddon`.
