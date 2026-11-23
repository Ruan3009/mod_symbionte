# Symbiote Spider — Minecraft Bedrock

Repositório de desenvolvimento do addon Symbiote Spider, separado do projeto Mark II.

## Versão atual
- **1.6.32 — Bedrock 26.60 API Alignment**
- Minecraft mínimo declarado: **1.26.60**.
- Script API estável: **@minecraft/server 2.11.0** e **@minecraft/server-ui 2.3.0**.
- Testes automatizados Node.js: **80 aprovados, 0 falhas**.
- Verificação estrutural: **60 JS/MJS e 33 JSONs**.
- Teste real no Minecraft Android 1.26.66.1: ainda pendente.

## Estado das fases
- Fase 1 — meteoros e impacto: **em andamento**.
- Fase 2 — incubação persistente do núcleo: **não iniciada**.

## Conteúdo armazenado
- docs/releases/: changelog, relatório QA, README técnico e checksums de cada release.
- docs/phases/phase-1-meteors.md: critérios de conclusão da fase 1.
- patches/: deltas de código compactados e instruções para reconstrução.
- O repositório ainda não é um espelho integral dos arquivos binários de mídia; o MCADDON e o ZIP-fonte são distribuídos separadamente.

## Regras
1. Cada versão parte da última fonte validada; nunca rebaixar sem autorização.
2. Preservar UUIDs, modelos, geometrias, texturas, animações, controladores, itens, habilidades, diálogos e áudio.
3. Testes Node não substituem a validação dentro do Minecraft Bedrock Android.
4. Não avançar de fase até cumprir os critérios da fase atual.
5. Não misturar arquivos do repositório mod-mark-2.
