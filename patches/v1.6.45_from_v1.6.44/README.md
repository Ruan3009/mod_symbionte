# Atualização incremental 1.6.44 → 1.6.45 (overlay ZIP)

A atualização inclui código, definições JSON, documentação e uma nova textura PNG. Por isso ela é fornecida como um ZIP de sobreposição binária, não como patch de texto.

1. Faça uma cópia de segurança da fonte completa 1.6.44.
2. Extraia `PATCH_v1.6.45_from_v1.6.44_overlay.zip` sobre a raiz da fonte 1.6.44, permitindo substituir os arquivos existentes.
3. Execute `npm test` e `npm run check` dentro de `SymbioteSpider_BP/`.

O ZIP contém apenas arquivos novos ou alterados; não há arquivos para excluir. Ele não é instalável no Minecraft: para instalar, importe `SymbioteSpider_v1.6.45_EnvironmentalRuptureCore.mcaddon`. Faça backup do mundo antes de atualizar.
