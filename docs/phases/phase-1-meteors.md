# Fase 1 — Meteoros e impacto

Status: **em andamento**.

## Implementado até 1.6.39
- Perfis por bioma via Dimension.getBiome na Script API 2.11.0, com fallback por blocos.
- Cratera adaptativa, água, fragmentos e liberação da gosma apenas em superfície seca segura.
- Pré-validação e revalidação do centro; crateras em lotes; cancelamento em falhas.
- Marcação persistente de construções por coluna, migração e indexação.
- Proteção fail-closed em falhas de leitura/gravação e em JSON corrompido.
- Quando excede 1.000 colunas ou 30.000 caracteres, trava persistente global bloqueia todos os meteoros sem descartar marcas antigas.
- A trava independente é lida antes da lista principal, então diagnósticos reconhecem a trava salva mesmo se o JSON principal estiver corrompido/ilegível.
- Colunas periféricas sem leitura confiável são registradas como incertas; falhas de escavação ou de colocação do piso/rim são registradas como incompletas.
- Fragmentos e simbiontes só são liberados se o centro estiver completo e nenhuma coluna periférica estiver incerta ou incompleta.
- Árvores naturais reconhecidas continuam sendo preservadas como exclusões intencionais.
- Simulações integradas importam o módulo real `meteor_events.js` com Script API falsa, incluindo saturação, falhas de armazenamento, scheduler, leitura periférica e escrita de blocos.

## Testes
- 1.6.39: **133 testes Node aprovados**; 66 JS/MJS e 33 JSONs.
- Resource Pack: somente `manifest.json` mudou em relação à 1.6.38; os demais arquivos foram comparados byte a byte e permaneceram idênticos.
- 147/147 referências de áudio conferidas; modelos, texturas e animações não foram modificados.
- Patch 1.6.39 aplicado à fonte limpa 1.6.38; a árvore resultante ficou idêntica à fonte 1.6.39 e passou novamente nos testes/checks.
- ZIP-fonte reaberto: 133 testes e verificador estrutural aprovados.
- Não houve execução dentro do Minecraft Bedrock Android nesta sessão.

## Limitações e risco conhecido
- Mocks não provam inicialização real da API, getBiome, eventos de construção, dynamic properties, partículas, sons ou desempenho.
- Se exceder a capacidade, todos os meteoros são bloqueados até manutenção explícita.
- Se a gravação da trava falhar, a sessão bloqueia em memória, mas a persistência após fechar o mundo não está confirmada.
- Marcas baseadas em eventos não identificam retroativamente todas as construções antigas feitas com blocos naturais.
- A 1.6.39 bloqueia o conteúdo do meteoro quando uma cratera fica incompleta, mas ainda não retoma automaticamente um impacto após descarregamento de chunk ou reinicialização do script.

## Critérios restantes
1. Confirmar eventos de colocação/quebra e persistência após fechar/reabrir.
2. Testar biomas e impactos terrestres/aquáticos.
3. Projetar uma rotina de recuperação/retomada de impactos interrompidos sem duplicar alterações.
4. Testar chunks descarregados, scheduler e recuperação no motor real.
5. Observar desempenho no Android.
6. Confirmar efeitos visuais, sons e Dimension.getBiome em runtime.
7. Projetar uma rotina de manutenção segura para liberar a trava de saturação sem perder proteções.

A fase 2 (incubação persistente do núcleo) permanece não iniciada.
