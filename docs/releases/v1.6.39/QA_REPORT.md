# Relatório de QA — Symbiote Spider 1.6.39

## Resultado
- Testes Node.js: **133 aprovados, 0 falhas**.
- Verificação estrutural: **66 arquivos JS/MJS** com sintaxe válida e **33 JSONs** parseados.
- Áudio: **147/147** caminhos/arquivos/referências conferidos.
- IDs e dependências de BP/RP: preservados e coerentes em 1.6.39.
- Script API estável: `@minecraft/server` 2.11.0; `@minecraft/server-ui` 2.3.0.
- Versão mínima do motor: 1.26.60.

## O que foi exercitado
1. Testes unitários da regra de liberação: centro concluído, bloqueio de construção, interrupção do lote, coluna incerta e coluna incompleta.
2. Simulação integrada de falha de leitura em coluna periférica após a aceitação do impacto.
3. Simulação integrada de falha de escrita/escavação em coluna periférica quando o centro já foi concluído.
4. Preservação das árvores como exclusões naturais intencionais.
5. Regressão de armazenamento de proteções, agendamento, limites de coordenadas e demais sistemas.

## Resultado de segurança
O conteúdo do meteoro não é mais liberado quando existe qualquer coluna de cratera que não pôde ser validada ou terminada. Uma árvore reconhecida continua sendo uma exclusão deliberada, não uma falha de leitura.

## Fora do escopo / pendências
- Não foi testado no motor Minecraft Bedrock: o aparelho para executar o addon está temporariamente indisponível.
- Ainda é necessário validar a reação a descarregamento real de chunks, comportamento de agenda no servidor e impacto em mundos reais.
- A atualização não implementa retomada persistente de um impacto interrompido; ela impede que um impacto incompleto libere fragmentos ou simbiontes.
- A fase 1 permanece em andamento; a fase 2 não começou.

## Preservação de recursos
A verificação final de pacote compara o Resource Pack inteiro com 1.6.38 e confirma que apenas `manifest.json` mudou. Texturas, geometria, animações, sons e demais arquivos permaneceram idênticos.
