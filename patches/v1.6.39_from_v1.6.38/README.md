# Patch 1.6.39 a partir da 1.6.38

Este patch atualiza a fonte 1.6.38 para 1.6.39. Ele é um diff de texto, não contém o MCADDON nem os recursos binários do Resource Pack.

## Aplicação
1. Extraia `SymbioteSpider_Source_v1.6.38_CoordinateBoundaryVerification.zip`.
2. Copie `PATCH_v1.6.39_from_v1.6.38.patch` para a raiz extraída.
3. Execute `patch -p1 < PATCH_v1.6.39_from_v1.6.38.patch`.
4. Execute `npm test` e `npm run check` dentro de `SymbioteSpider_BP/`.

O patch foi aplicado em uma cópia limpa da fonte 1.6.38; a árvore resultante foi comparada arquivo a arquivo com a fonte 1.6.39 e passou novamente nos 133 testes e no verificador estrutural.

Para usar a versão no jogo, prefira o arquivo `SymbioteSpider_v1.6.39_CraterColumnIntegrity.mcaddon`.
