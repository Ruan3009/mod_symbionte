# Symbiote Spider — Minecraft Bedrock

Repositório de desenvolvimento do addon Symbiote Spider, separado do projeto Mark II.

## Versão atual
- **1.6.48 — Flame Lethality & Sonic Expulsion**
- Minecraft mínimo: **1.26.60**; APIs estáveis `@minecraft/server` 2.11.0 e `@minecraft/server-ui` 2.3.0.
- Testes Node.js: **198 aprovados, 0 falhas**.
- Verificação estrutural: **72 JS/MJS, 37 JSON e 147/147 referências de áudio**.
- Fase 1: implementação de código concluída; validação Bedrock real pendente externamente.
- Fase 2: em andamento; fase 5 recebeu a primeira implementação das fraquezas.

## Fraquezas da 1.6.48
- **Fogo:** somente dano confirmado de chama acumula exposição e dano; aos 100 pontos, o indivíduo é desintegrado permanentemente. Quando o fogo cessa, a exposição diminui lentamente. Lava, magma, temperatura e explosões genéricas isoladas não ativam a regra.
- **Som:** tocar manualmente um sino próximo acrescenta 14 pontos; um impacto confirmado de Sonic Boom do Warden acrescenta 40. Aos 28 pontos, autonomia e controle involuntário ficam suspensos; aos 65, a desorientação é severa; aos 100, o simbionte é expulso vivo. O som não o mata.

Essa diferença é intencional: fogo é letal; som rompe o vínculo e prejudica os sentidos, mas não destrói o organismo. A letalidade permanente do fogo é uma regra de design aprovada para o addon, não uma lei universal sem exceções nos quadrinhos.

## Planejamento
- [Roteiro das nove fases](docs/PHASE_ROADMAP_PTBR.md)
- [Pesquisa dos quadrinhos aplicada às nove fases](docs/COMICS_ADAPTATION_ROADMAP_PTBR.md)
- [Fase 1 — meteoro e impacto](docs/phases/phase-1-meteors.md)
- [Fase 2 — núcleo e incubação](docs/phases/phase-2-incubation.md)
- [Fase 5 — biologia e fraquezas](docs/phases/phase-5-biology.md)

## Documentação da 1.6.48
- [Changelog](docs/releases/v1.6.48/CHANGELOG.md)
- [Relatório de QA](docs/releases/v1.6.48/QA_REPORT.md)
- [Instalação](docs/releases/v1.6.48/README_PTBR.md)
- [Artefatos e hashes](docs/releases/v1.6.48/ARTIFACTS.md)
- [Patch incremental](patches/v1.6.48_from_v1.6.47/README.md)

## Limitações conhecidas
A fraqueza do sino detecta interação manual com `minecraft:bell`; sino acionado por redstone/projétil ainda não está conectado. O Sonic Boom é reconhecido quando atinge uma entidade. O núcleo continua usando `minecraft:geometry.full_block` e texturas 16×16; a malha 3D Void Meteor ainda não foi importada.

Testes Node usam mocks. Não houve execução no Minecraft Bedrock Android nesta sessão, portanto dano real, persistência após reinício/chunk reload, efeitos, toque e desempenho ainda precisam de validação in-game.

## Fonte e distribuição
Os pacotes e o ZIP-fonte completo são fornecidos como artefatos desta conversa. A conexão atual do GitHub permite atualizar documentação e arquivos de texto, mas não oferece uma operação de upload de assets binários para Releases ou Git LFS; o ZIP-fonte ainda não está anexado à Release do repositório.
