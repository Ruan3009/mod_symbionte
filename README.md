# Symbiote Spider — Minecraft Bedrock

Repositório de desenvolvimento do addon Symbiote Spider, separado do projeto Mark II.

## Versão atual
- **1.6.50 — Embryonic Flame & Sonic Response**
- Minecraft mínimo: **1.26.60**; APIs estáveis `@minecraft/server` 2.11.0 e `@minecraft/server-ui` 2.3.0.
- Testes Node.js: **218 aprovados, 0 falhas**.
- Verificação estrutural: **72 JS/MJS, 37 JSON e 147/147 referências de áudio**.
- Fase 1: implementação de código concluída; validação Bedrock real pendente.
- Fase 2: em andamento; fogo e som agora também afetam o núcleo embrionário.

## Reação do núcleo na 1.6.50
**Fogo:** blocos adjacentes `fire`, `soul_fire`, `campfire` e `soul_campfire` ativos elevam a exposição em 22 pontos/s. Aos 100, o núcleo vira `sterile` permanentemente e nunca libera `ss:symbiote`. Sem chama, exposição cai 1,5 ponto/s. Lava, magma e temperatura isolada não contam.

**Som:** sino tocado manualmente a até 16 blocos acrescenta 14 pontos; Sonic Boom confirmado ao atingir entidade, com núcleo a até 12 blocos, acrescenta 40. A partir de 28, incubação e temporizador de ruptura ficam pausados; a partir de 65, a perturbação é severa. Decai 0,35 ponto/s e o ciclo retoma abaixo de 28. Som não mata o embrião nem provoca nascimento prematuro.

A textura `sterile` mantém a geometria e escurece a casca, apagando o brilho. A análise mostra exposição de chama, perturbação sônica e estado de pausa.

## Preservação
Alimentação por fragmento, callback integrado de clique/toque, Controle Symbiote no Criativo, backup do índice corrompido, reconciliação por token/tag, prevenção de duplicatas e proteção contra mineração da 1.6.49 continuam funcionando. Núcleos legados já marcados `sterile` também permanecem terminais.

## Planejamento
- [Roteiro das nove fases](docs/PHASE_ROADMAP_PTBR.md)
- [Pesquisa dos quadrinhos aplicada às nove fases](docs/COMICS_ADAPTATION_ROADMAP_PTBR.md)
- [Fase 2 — núcleo e incubação](docs/phases/phase-2-incubation.md)
- [Fase 5 — biologia e fraquezas](docs/phases/phase-5-biology.md)

## Documentação da 1.6.50
- [Changelog](docs/releases/v1.6.50/CHANGELOG.md)
- [Relatório de QA](docs/releases/v1.6.50/QA_REPORT.md)
- [Instalação](docs/releases/v1.6.50/README_PTBR.md)
- [Artefatos e hashes](docs/releases/v1.6.50/ARTIFACTS.md)
- [Patch incremental](patches/v1.6.50_from_v1.6.49/README.md)

## Limitações conhecidas
Sino por redstone/projétil ainda não é detectado. Sonic Boom é reconhecido quando atinge uma entidade; colisão com bloco vazio não é detectada. O núcleo ainda usa `minecraft:geometry.full_block` e textura 16×16; a malha 3D Void Meteor continua pendente.

Testes Node usam mocks. Não houve execução no Minecraft Bedrock Android 1.26.66.1 nesta sessão; comportamento real dos eventos, textura, persistência após reinício/chunk reload e desempenho precisam de validação in-game.
