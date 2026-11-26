# Symbiote Spider 1.6.42 — estado real da gosma

A 1.6.42 corrige um problema funcional nas gosmas nascidas de meteoros: o estado escolhido para cada organismo era salvo numa propriedade dinâmica, mas a IA consulta uma propriedade de componente diferente.

## Correções
- `dormant`, `active`, `aggressive` e `wild` agora são escritos em `ss:state`, a propriedade de componente usada pela IA.
- A espécie visual correta é definida e verificada antes da tag de recuperação.
- Identidade e dados essenciais são conferidos antes de a entidade ser considerada pronta.
- Entidades incompletas são removidas quando possível e não são duplicadas para compensar falhas.
- Mundos atualizados da 1.6.41 migram o estado dinâmico antigo para a propriedade real sem reaplicar estados obsoletos.
- Investigar e despertar agora consultam o mesmo estado que o ciclo de vida utiliza.
- Os 32 perfis têm seletores visuais exclusivos.

## Verificação
**151 testes automatizados** passaram; **68 scripts JS/MJS**, **33 JSONs** e **147/147 caminhos de áudio** passaram na checagem. Os testes usam mocks, não Minecraft real.

A fase 1 permanece em andamento. A fase 2 ainda não foi iniciada. Faça backup do mundo antes de atualizar.
