# Relatório de QA — Symbiote Spider 1.6.46

## Resultado automatizado
- `npm test`: **187 aprovados, 0 falhas**.
- `npm run check`: **70** arquivos JS/MJS com sintaxe válida; **37** JSONs analisados.
- Áudio: **147/147** referências e caminhos verificados; os arquivos OGG foram preservados byte a byte em relação à 1.6.45.
- BP/RP: versão 1.6.46; UUIDs/dependências recíprocos preservados; APIs estáveis `@minecraft/server` 2.11.0 e `@minecraft/server-ui` 2.3.0; engine mínimo 1.26.60.

## Cobertura nova da alimentação
1. Reserva nutritiva inicia em zero e permanece dentro do limite de 1 KiB por bloco.
2. Cada fragmento acrescenta 8 pontos, com máximo de 40.
3. Cooldown impede repetição rápida da interação.
4. Núcleos prontos/rompendo não consomem fragmentos.
5. Falha na gravação não consome o item.
6. Falha na atualização do inventário reverte a reserva e preserva o fragmento no mock.
7. A alimentação não acelera o progresso.
8. A reserva é transferida para `ss:energy` no nascimento, com teto de 100.

## Preservação e integridade
- Base: fonte completa 1.6.45.
- Resource Pack: geometria, texturas, animações e OGGs preservados; somente a versão do manifest foi atualizada.
- Behavior Pack: scripts de incubação, testes, documentação e manifest atualizados; nenhum arquivo do projeto foi removido.
- Patch aplicado a uma cópia limpa do fonte 1.6.45; a reconstrução resultou em árvore idêntica à fonte 1.6.46 (593 arquivos).
- Os packs extraídos do `.mcaddon` foram comparados byte a byte com os pacotes de origem.
- ZIPs passaram na verificação CRC; hashes SHA-256 dos cinco artefatos conferidos.

## Limitações de runtime
- Minecraft Bedrock Android 1.26.66.1 não foi executado nesta sessão.
- Node/mocks não provam a interação real, consumo do inventário no Bedrock, persistência após reinício/chunk unload, renderização, efeitos sonoros ou desempenho Android.
- A geometria ainda é `minecraft:geometry.full_block` e as texturas são 16×16. A malha 3D externa não foi integrada nesta versão.

## Estado
A fase 2 continua em andamento. A alimentação biológica está implementada no código e coberta por testes automatizados, mas ainda precisa ser validada dentro do Minecraft.
