# Relatório de QA — Symbiote Spider 1.6.41

## Resultado automatizado
- `npm test`: **142 aprovados, 0 falhas**.
- `npm run check`: **66 arquivos JS/MJS** com sintaxe válida; **33 JSONs** parseados.
- Áudio: **147/147** referências/caminhos conferidos.
- Manifestos BP/RP: versão 1.6.41, dependências recíprocas e UUIDs preservados.
- APIs declaradas: `@minecraft/server` 2.11.0 e `@minecraft/server-ui` 2.3.0.
- Motor mínimo: 1.26.60.

## Cobertura nova de recuperação do payload
1. A intenção de cada item é persistida antes de executar `spawnItem`/`spawnEntity`; falha no checkpoint bloqueia o spawn até a retomada.
2. Se o spawn e a tag exclusiva forem concluídos, mas a gravação posterior do status falhar, a retomada consulta a tag e reconhece o mesmo item/organismo sem duplicá-lo.
3. Se um item ficou em `attempted`, mas não houver entidade marcada para confirmá-lo, o estado vira `uncertain`; o addon não repete aquela chamada, mas continua com as entradas `pending`.
4. O diagnóstico informa progresso, quantidade confirmada e quantidade incerta do payload.
5. Um diário legado 1.6.40 que já estava em `payload_started` é fechado sem repetir o antigo payload não rastreado por entidade.
6. A validação rejeita planos estruturais inválidos, preservando o registro e bloqueando novas quedas.
7. Testes de regressão permanecem verdes para a cratera persistente, conflito com alterações do jogador, proteção de construções, chuva/biomas/água, itens, habilidades, Venom, modelos, animações e áudio.

## Integridade e preservação
- Resource Pack comparado com 1.6.40: somente `manifest.json` foi alterado; todos os demais arquivos são idênticos.
- UUIDs de cabeçalho, módulos e dependências BP/RP mantidos.
- Arquivos de áudio e modelos não foram modificados nesta atualização.
- Pacotes BP/RP/MCADDON e fonte reabertos e CRC-validados; hashes SHA-256 conferidos.
- Patch incremental aplicado sobre cópia limpa da fonte 1.6.40: **zero arquivos ausentes, extras ou diferentes** em relação à árvore final 1.6.41.
- ZIP-fonte extraído e comparado com a árvore de trabalho: **zero arquivos ausentes, extras ou diferentes**.

## Sem validação no motor Minecraft
- Não foi executado Minecraft Bedrock Android 1.26.66.1 nesta sessão.
- A simulação não comprova que tags de entidade e dynamic properties persistam corretamente durante encerramento forçado, descarga de chunk ou reinício do mundo.
- Também não comprova desempenho real em celular, áudio, renderização ou física.

## Estado do projeto
- Fase 1 — meteoros e impacto: **em andamento**.
- Fase 2 — núcleo persistente/incubação: **não iniciada**.

## Trade-off
O protocolo é at-most-once por entrada. A intenção é registrada antes do spawn. Se o jogo fechar no intervalo entre a criação do objeto e a aplicação/serialização da tag, o item pode ficar incerto ou ausente; ele não será recriado automaticamente. Isso evita duplicatas e permite que as demais entradas ainda pendentes prossigam, mas não é uma transação exatamente-uma-vez.
