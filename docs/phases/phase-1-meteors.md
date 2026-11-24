# Fase 1 — Meteoros e impacto

Status: **em andamento**.

## Implementado até 1.6.38
- Perfis por bioma via Dimension.getBiome na Script API 2.11.0, com fallback por blocos.
- Cratera adaptativa, água, fragmentos e liberação da gosma apenas em superfície seca segura.
- Pré-validação e revalidação do centro; crateras em lotes; cancelamento em falhas.
- Marcação persistente de construções por coluna, migração e indexação.
- Proteção fail-closed em falhas de leitura/gravação e em JSON corrompido.
- Quando excede 1.000 colunas ou 30.000 caracteres, trava persistente global bloqueia todos os meteoros sem descartar marcas antigas.
- A trava independente é lida antes da lista principal, então diagnósticos reconhecem a trava salva mesmo se o JSON principal estiver corrompido/ilegível.
- Simulações integradas importam o módulo real meteor_events.js com Script API falsa, incluindo saturação, falhas de armazenamento e scheduler.
- 1.6.38 ampliou os testes de coordenadas negativas, borda horizontal ±30.000.000, Y=-64/Y=319 e isolamento entre Overworld, Nether e End.

## Testes
- 1.6.38: 131 testes Node aprovados; 66 JS/MJS e 33 JSONs.
- Resource Pack: 331 arquivos; 330 além do manifesto principal idênticos à 1.6.37; 147 OGGs e 144 PNGs íntegros.
- Patch aplicado à fonte limpa: 497 arquivos, sem ausências, extras ou diferenças.
- ZIP-fonte reaberto: 498 arquivos idênticos à árvore de desenvolvimento; testes/checks aprovados.
- Não houve execução dentro do Minecraft Bedrock Android nesta sessão.

## Limitações e risco conhecido
- Mocks não provam inicialização real da API, getBiome, eventos de construção, dynamic properties, partículas, sons ou desempenho.
- Se exceder a capacidade, todos os meteoros são bloqueados até manutenção explícita.
- Se a gravação da trava falhar, a sessão bloqueia em memória, mas a persistência após fechar o mundo não está confirmada.
- Marcas baseadas em eventos não identificam retroativamente todas as construções antigas feitas com blocos naturais.

## Critérios restantes
1. Confirmar eventos de colocação/quebra e persistência após fechar/reabrir.
2. Testar biomas e impactos terrestres/aquáticos.
3. Testar chunks descarregados, scheduler e recuperação no motor real.
4. Observar desempenho no Android.
5. Confirmar efeitos visuais, sons e Dimension.getBiome em runtime.
6. Projetar uma rotina de manutenção segura para liberar a trava de saturação sem perder proteções.

A fase 2 (incubação persistente do núcleo) permanece não iniciada.
