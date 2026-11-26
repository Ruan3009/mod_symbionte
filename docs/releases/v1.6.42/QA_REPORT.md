# Relatório de QA — Symbiote Spider 1.6.42

## Resultado automatizado
- `npm test`: **151 aprovados, 0 falhas**.
- `npm run check`: **68 arquivos JS/MJS** com sintaxe válida; **33 JSONs** analisados.
- Áudio: **147/147** referências/caminhos conferidos.
- Manifestos BP/RP: versão 1.6.42; dependências recíprocas e UUIDs preservados.
- APIs estáveis declaradas: `@minecraft/server` 2.11.0 e `@minecraft/server-ui` 2.3.0; motor mínimo 1.26.60.

## Cobertura nova
1. Simbiontes de meteoros recebem `ss:state` através da propriedade de componente, não de uma propriedade dinâmica homônima.
2. Simbiontes de meteoros recebem `ss:species` a partir do mapeamento visual correto.
3. Os seis campos de identidade e todas as propriedades essenciais do payload precisam ser lidos de volta com os valores esperados antes da tag de recuperação.
4. Falha de inicialização remove a entidade parcialmente configurada quando possível e registra resultado incerto sem repetição automática.
5. `awakenNearby` consulta e grava o estado de componente; uma propriedade dinâmica conflitante não controla o resultado.
6. Valores dinâmicos legados `ss:state` da 1.6.41 migram para a propriedade de componente. Um marcador persistente impede que o valor migrado sobrescreva mudanças posteriores; falhas de gravação preservam o dado para nova tentativa.
7. Todos os 32 perfis de simbionte mapeiam para seletores visuais inteiros, únicos e dentro do intervalo 0–31 declarado pela entidade.
8. Testes de regressão do diário de impacto, crateras, proteção de construções, itens, habilidades, Venom, modelos, animações e áudio continuam passando.

## Preservação
- Resource Pack comparado com a 1.6.41: somente `manifest.json` mudou.
- Os 330 outros arquivos do Resource Pack são byte a byte idênticos.
- UUIDs de cabeçalho, módulos e dependências BP/RP mantidos.
- Source ZIP, packs e MCADDON reabertos; CRCs passaram e hashes SHA-256 estão no arquivo da release.

## Limitação de runtime
Não houve execução dentro do Minecraft Bedrock Android 1.26.66.1. Os testes Node usam objetos simulados da Script API. Eles não provam persistência real de propriedades de componente, tags de entidade, dynamic properties, descarregamento/recarregamento de chunks, scheduler, renderização, física, áudio ou desempenho Android.

## Estado do projeto
- Fase 1 — chegada e impacto: **em andamento**.
- Fase 2 — núcleo persistente/incubação: **não iniciada**.
