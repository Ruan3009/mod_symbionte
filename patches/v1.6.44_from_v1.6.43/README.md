# Atualização incremental 1.6.43 → 1.6.44 (overlay ZIP)

A atualização inclui código, definições JSON e texturas PNG. Por isso ela é fornecida como um ZIP de sobreposição binária, não como um patch de texto.

1. Faça uma cópia de segurança da fonte completa 1.6.43.
2. Extraia `PATCH_v1.6.44_from_v1.6.43_overlay.zip` sobre a raiz da fonte 1.6.43, permitindo substituir os arquivos existentes.
3. Execute `npm test` e `npm run check` dentro de `SymbioteSpider_BP/`.

O ZIP contém apenas arquivos novos ou alterados; não há arquivos para excluir. Ele não é instalável no Minecraft: para instalar, importe o MCADDON. Faça backup do mundo antes de atualizar.
