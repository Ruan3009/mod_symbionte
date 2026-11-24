# Symbiote Spider 1.6.36 — Build Protection Capacity Lock

Continuação direta da 1.6.35. Compatibilidade declarada: Minecraft 1.26.60+; APIs estáveis `@minecraft/server` 2.11.0 e `@minecraft/server-ui` 2.3.0.

## Mudança principal

A proteção de construções não descarta mais as marcações antigas quando chega ao limite. O codificador não corta a lista para caber no limite de 30.000 caracteres, e o decodificador não transforma JSON corrompido em uma lista vazia.

Quando a capacidade de colunas ou de caracteres é excedida, o addon grava a chave booleana `ss:meteor_build_marks_overflow`. Enquanto ela estiver ativa, todos os possíveis locais são tratados como protegidos e todos os meteoros são cancelados. Isso é deliberadamente conservador: é melhor parar os impactos do que arriscar apagar uma construção.

A trava não é removida automaticamente quando blocos são quebrados, porque o addon não sabe se todas as construções que ultrapassaram a capacidade foram removidas. Uma futura rotina de manutenção poderá permitir uma reavaliação explícita.

Se a gravação da própria trava falhar, o bloqueio permanece ativo na sessão atual, mas o diagnóstico informará `overflowPersisted: false`. Nesse caso, não feche o mundo sem resolver a falha de armazenamento, porque a persistência não pôde ser confirmada.

## Verificações
- 125 testes Node aprovados, 0 falhas.
- 66 arquivos JS/MJS e 33 JSONs verificados.
- 330 arquivos do RP byte a byte idênticos à 1.6.35, excluindo apenas o manifesto principal; o pack contém 331 arquivos no total.
- 147 OGGs e 144 PNGs íntegros.

Os testes usam mocks da Script API. Não substituem a validação dentro do Minecraft Bedrock Mobile 1.26.66.1. A fase 1 permanece aberta até a confirmação real no jogo.
