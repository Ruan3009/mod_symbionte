# Symbiote Spider — Minecraft Bedrock

Repositório de desenvolvimento do addon Symbiote Spider, separado do projeto Mark II.

## Versão atual
- **1.6.34 — Meteor Integrity & Failure Safety**
- Minecraft mínimo declarado: **1.26.60**.
- Script API estável: **@minecraft/server 2.11.0** e **@minecraft/server-ui 2.3.0**.
- Testes automatizados Node.js: **114 aprovados, 0 falhas**.
- Verificação estrutural: **66 JS/MJS e 33 JSONs**.
- Simulação de integração: módulo real de meteoros executado com Script API falsa e mundo/blocos simulados.
- Teste real no Minecraft Android 1.26.66.1: pendente; o usuário informou que o celular está temporariamente indisponível.

## Estado das fases
- Fase 1 — meteoros e impacto: **em andamento**.
- Fase 2 — incubação persistente do núcleo: **não iniciada**.

## Conteúdo armazenado
- docs/releases/: changelogs, relatórios QA, README técnico e checksums.
- docs/PHASE_ROADMAP_PTBR.md: roteiro das nove fases.
- docs/phases/phase-1-meteors.md: critérios de conclusão da fase 1.
- patches/: deltas compactados entre versões, com instruções para reconstrução.
- O repositório ainda não é um espelho integral dos binários de mídia; o MCADDON instalável e o ZIP-fonte completo são distribuídos separadamente.

## Regras
1. Cada versão parte da última fonte validada; nunca rebaixar sem autorização.
2. Preservar UUIDs, modelos, geometrias, texturas, animações, controladores, itens, habilidades, diálogos e áudio.
3. Testes Node e mocks não substituem a validação dentro do Minecraft Bedrock Android.
4. Não avançar de fase até cumprir os critérios da fase atual.
5. Não misturar este projeto com o repositório mod-mark-2.
