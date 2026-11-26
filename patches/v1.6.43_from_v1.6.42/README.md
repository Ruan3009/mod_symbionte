# Patch incremental 1.6.42 → 1.6.43

Este patch atualiza a fonte completa da 1.6.42 com o primeiro ciclo persistente de núcleo/incubação da fase 2.

O patch gzip é distribuído como arquivo separado da release. Ele não é um pacote instalável e não substitui o MCADDON. Aplique-o apenas sobre uma cópia de backup da fonte 1.6.42.

Depois de extrair o patch, aplique na raiz da fonte:

    patch -p1 --batch < PATCH_v1.6.43_from_v1.6.42.patch
    cd SymbioteSpider_BP
    npm test
    npm run check

Faça backup da fonte e do mundo antes de atualizar. Testes Node usam mocks e não substituem validação dentro do Bedrock.
