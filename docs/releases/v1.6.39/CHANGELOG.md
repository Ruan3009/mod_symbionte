# Symbiote Spider 1.6.39 — Crater Column Integrity

Continuação direta da 1.6.38. Esta atualização endurece a condição para liberar fragmentos e simbiontes depois da geração da cratera.

## Correção principal
Antes, a conclusão do impacto exigia que a coluna central estivesse completa. Colunas periféricas podiam ficar inacessíveis ou falhar durante a escavação e, ainda assim, o sistema poderia tratar o trabalho como concluído e liberar o conteúdo do meteoro.

Agora:
- Colunas sem leitura confiável são contabilizadas como incertas.
- Falhas ao remover camadas ou colocar o material do piso/rim são contabilizadas como colunas incompletas.
- A liberação de fragmentos e simbiontes exige centro completo, nenhuma coluna incerta e nenhuma coluna incompleta.
- Colunas com árvores naturais são registradas como exclusões intencionais e continuam preservadas; sozinhas, não bloqueiam a liberação.
- A mensagem de diagnóstico informa quantas colunas ficaram sem verificação e quantas não foram concluídas.

## Testes adicionados
- Falha de leitura em uma coluna periférica depois que o impacto já foi aceito.
- Falha de escavação em uma coluna periférica, mesmo com o centro concluído.
- Regra unitária que diferencia colunas incertas/incompletas de árvores naturais preservadas.

## Preservação
- Nenhum modelo, geometria, textura, animação, item, habilidade, diálogo ou áudio foi alterado.
- O Resource Pack só recebeu a atualização do manifesto para 1.6.39; os demais arquivos foram comparados byte a byte com a versão anterior.
- IDs, UUIDs e dependências dos packs foram preservados.

## Verificações
- `npm test`: 133 aprovados, 0 falhas.
- `npm run check`: 66 arquivos JS/MJS e 33 JSONs verificados; 147/147 referências de áudio válidas.
- APIs estáveis mantidas: `@minecraft/server` 2.11.0 e `@minecraft/server-ui` 2.3.0.
- Minecraft mínimo declarado: 1.26.60.

## Limitação
Os novos cenários de falha foram executados com simulação Node.js e mocks da Script API. Isso não equivale a teste dentro do Minecraft Bedrock Mobile 1.26.66.1. A fase 1 continua em andamento até a validação no jogo e a cobertura restante de recuperação/segurança.
