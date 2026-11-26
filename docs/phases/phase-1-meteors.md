# Fase 1 — Meteoros e impacto

Status: **implementação concluída para avanço do projeto; validação in-game externa pendente**.

## Implementado até 1.6.42
- Perfis ambientais por bioma, com fallback por blocos.
- Cratera adaptativa, leitura de superfície, comportamento específico para água e liberação somente em áreas naturais seguras.
- Pré-validação e revalidação do centro; crateras em lotes; cancelamento seguro diante de falhas.
- Marcação persistente de construções por coluna, migração e indexação.
- Proteção fail-closed em falhas de leitura/gravação e JSON corrompido.
- Ao exceder a capacidade das marcas de construções, uma trava persistente global bloqueia meteoros sem descartar proteções antigas.
- Colunas periféricas sem leitura confiável são tratadas como incertas; falhas de escavação/piso/borda são incompletas.
- Fragmentos e entidades de payload só são gerados quando o centro está concluído e não há coluna incerta/incompleta.
- Diário persistente por impacto, cursor determinístico, operações de bloco verificadas e retomada de colunas.
- Retomada não sobrescreve blocos que jogadores tenham alterado durante uma pausa.
- Payload por entrada com estados `pending`, `attempted`, `spawned` e `uncertain`.
- Tags exclusivas para reconhecer entidades criadas após falha de checkpoint, sem repetir tentativas incertas.
- Estado `ss:state` corrigido como propriedade de componente real; espécie visual e identidade confirmadas antes da tag de recuperação.
- Migração de estados antigos da 1.6.41.

## Critérios de implementação
Todos os pontos exercitáveis por código, testes unitários, simulações, validação estrutural e análise de recursos foram implementados e cobertos. A trava persistente por saturação é conservadora por projeto: não descarta marcas antigas. Um fluxo explícito de auditoria/limpeza pode ser feito como tarefa de manutenção futura e não bloqueia a conclusão da implementação de meteoros.

## Validação externa pendente
Os seguintes ensaios exigem executar Minecraft Bedrock real e não podem ser comprovados apenas por Node mocks:
1. Observar impactos em biomas e terrenos distintos, incluindo água, árvores e encostas.
2. Confirmar proteção de construções em sessão real.
3. Descarregar/recarregar chunks e reiniciar o mundo/script para observar a recuperação real.
4. Observar ausência de duplicatas no motor.
5. Verificar o nascimento, a aparência e o estado da gosma dentro do jogo.
6. Medir desempenho e estabilidade no Android.

Esses testes não bloqueiam a programação da fase 2, pois o dispositivo de execução não está disponível. Permanecem como validação externa antes de considerar o addon testado no runtime ou pronto para publicação.

## Baseline automatizada 1.6.42
- `npm test`: **151 aprovados, 0 falhas**.
- `npm run check`: **68 JS/MJS**, **33 JSONs**, **147/147** caminhos de áudio.
- Resource Pack e Behavior Pack reabertos; UUIDs/dependências conferidos.
- Nenhuma execução dentro do Bedrock Android foi realizada.

## Estado
A fase 1 está fechada no nível de implementação. A fase 2 pode começar. O runtime Bedrock fica marcado como “não testado”, nunca como “aprovado”.
