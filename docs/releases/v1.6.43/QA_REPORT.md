# Relatório de QA — Symbiote Spider 1.6.43

## Resultado automatizado
- npm test: 167 aprovados, 0 falhas.
- npm run check: 70 arquivos JS/MJS com sintaxe válida; 35 JSONs analisados.
- Áudio: 147/147 referências/caminhos conferidos.
- Manifestos BP/RP: versão 1.6.43, dependências recíprocas e UUIDs preservados.
- APIs estáveis declaradas: @minecraft/server 2.11.0 e @minecraft/server-ui 2.3.0; motor mínimo 1.26.60.

## Cobertura nova da fase 2
1. Taxas por ambiente são determinísticas e têm fallback neutro.
2. O núcleo percorre selado, despertando, ativo e pronto segundo o progresso.
3. O progresso tem limite por ciclo e nunca ultrapassa a duração configurada.
4. Falha ao gravar o checkpoint de progresso pausa a incubação.
5. A gosma não aparece antes do estágio pronto.
6. A liberação transfere identidade, espécie e estado do núcleo para a gosma.
7. A intenção de liberação é gravada antes do spawn.
8. Uma entidade marcada é reconhecida após reinício/checkpoint e não é duplicada.
9. Tentativa sem resultado confirmável vira incerta e não é repetida.
10. Falha de inicialização remove a gosma parcial quando possível e preserva o núcleo incerto.
11. Investigação/diagnóstico expõem o progresso do núcleo.
12. Payloads antigos symbiote continuam aceitos; novos impactos usam core.

## Preservação
- Behavior Pack: nova entidade entities/meteor_core.json, módulo scripts/meteor_incubation.js, testes e documentos; manifestos e versão atualizados.
- Resource Pack: novo entity/meteor_core.entity.json e manifesto atualizado.
- Resource Pack: 331 arquivos na base anterior; agora 332. Todos os 331 anteriores foram mantidos; somente manifest.json mudou e entity/meteor_core.entity.json foi adicionado.
- UUIDs de cabeçalho, módulos e dependências BP/RP mantidos.
- O patch da fonte foi aplicado sobre uma cópia limpa da 1.6.42 e comparado arquivo a arquivo com a árvore final: 559 arquivos, zero ausentes, extras ou diferentes. npm test e npm run check também passaram na cópia reconstruída.
- Os arquivos BP/RP/MCADDON/fonte passaram CRC de ZIP; o MCADDON contém exatamente os dois mcpack. SHA-256 dos pacotes e patch está em SHA256SUMS_v1.6.43.txt.

## Limitações de runtime
- Não houve execução dentro do Minecraft Bedrock Android 1.26.66.1.
- Node usa mocks; não prova persistência real da entidade, chunk unload/reload, spawn/renderização, animações, efeitos ou desempenho.
- A etapa ainda não usa temperatura, luz ou água reais: só aplica o modificador inicial por perfil ambiental.
- O núcleo usa temporariamente a geometria compacta da gosma como placeholder visual.

## Estado
- Fase 1: implementação concluída; validação real pendente e não bloqueadora para seguir desenvolvendo.
- Fase 2: em andamento; primeiro ciclo persistente implementado, ainda faltam interações, condições biológicas, efeitos e refinamento visual.
