# QA — Symbiote Spider 1.6.51

## Resultado
- `npm test`: **223 aprovados, 0 falhas**.
- `npm run check`: **72 JavaScript/MJS**, **38 JSONs**, BP/RP manifests e dependências estáveis verificados, 147/147 referências de áudio válidas.
- A mesma suíte e checker foram executados na árvore reconstruída pelo overlay: 223/223 e check aprovado.

## Cobertura de recuperação
- Snapshot e índice fazem rollback conjunto quando a gravação do índice falha.
- Recuperação de núcleo removido restaura estágio, progresso e reserva.
- Posição ocupada nunca é substituída.
- Se spawn já foi tentado, tag/token impede o segundo nascimento; sem confirmação, não restaura às cegas.

## Cobertura de carga
- Teste com 40 núcleos confirma deduplicação da fila, esvaziamento e máximo de 16 processados por tick.
- Limite mundial de 256 preservado.
- Isso não mede FPS nem latência no Bedrock Android.

## Cobertura do modelo
- Exatamente oito cuboides grandes.
- Testes validam tamanhos, base no nível inferior, limites de 30 px, ID e UVs.
- Sete atlas referenciados, PNGs válidos de 128×128.
- Teste estrutural não substitui renderização no Minecraft.

## Integridade dos pacotes
- Fonte 1.6.50: 645 arquivos; fonte 1.6.51: 661.
- Patch: 35 entradas (16 adicionadas, 19 modificadas, zero removidas).
- Patch aplicado a cópia limpa: 661 arquivos, zero ausentes, extras ou diferentes.
- BP: 159 entradas; RP: 341; conteúdos comparados byte a byte com as pastas-fonte.
- MCADDON contém exatamente os dois MC_PACKs correspondentes.
- CRC de todos os ZIPs passou.
- 147 OGGs comparados byte a byte com a 1.6.50.
- SHA-256 dos cinco artefatos verificado.

## Limitações
Minecraft Bedrock Android 1.26.66.1 não foi executado. Testes Node usam mocks e não comprovam FPS, renderização, colisão, persistência no engine ou eventos in-game. Recuperação exige Criativo, mesma dimensão, raio de 48 blocos, chunk carregado e posição livre. A geometria é uma reconstrução a partir das capturas, não a malha Sketchfab.
