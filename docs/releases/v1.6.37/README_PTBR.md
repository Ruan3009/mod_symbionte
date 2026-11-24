# Symbiote Spider 1.6.37 — Persisted Lock Diagnostics

Continuação direta da 1.6.36. Compatibilidade declarada: Minecraft 1.26.60+; APIs estáveis `@minecraft/server` 2.11.0 e `@minecraft/server-ui` 2.3.0.

## Mudança principal
A trava de saturação `ss:meteor_build_marks_overflow` agora é lida antes da lista principal de marcações. Se a lista estiver corrompida ou temporariamente indisponível, o diagnóstico ainda reconhece a trava salva separadamente. O terreno permanece não seguro para impacto.

## Verificações
- 127 testes Node aprovados, 0 falhas.
- 66 arquivos JS/MJS e 33 JSONs verificados.
- 330 arquivos do RP além do manifesto principal byte a byte idênticos à 1.6.36; 147 OGGs e 144 PNGs íntegros.
- Patch 1.6.36 → 1.6.37 aplicado em cópia limpa: 489 arquivos, zero diferenças. Testes e checks passaram.
- ZIP-fonte reaberto: 489 arquivos iguais à árvore de desenvolvimento; testes e checks passaram.

O teste real dentro do Minecraft Bedrock Mobile 1.26.66.1 continua pendente. A fase 1 permanece em andamento.
