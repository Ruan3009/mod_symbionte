# Symbiote Spider — Minecraft Bedrock

Repositório de desenvolvimento do addon Symbiote Spider, separado do projeto Mark II.

## Versão atual
- **1.6.47 — Core Integrity & Index Recovery**
- Minecraft mínimo: **1.26.60**; APIs estáveis `@minecraft/server` 2.11.0 e `@minecraft/server-ui` 2.3.0.
- Testes Node.js: **190 aprovados, 0 falhas**.
- Verificação: **70 arquivos JS/MJS, 37 JSONs e 147/147 referências de áudio**.
- Fase 1: implementação de código concluída; validação dentro do Bedrock pendente.
- Fase 2: em andamento.

## Mudança da 1.6.47
A mineração manual de `ss:meteor_core_block` agora é cancelada para proteger progresso, identidade e reserva nutritiva contra remoção acidental. Se o núcleo persistir, mas sua coordenada desaparecer do índice mundial, o tick tenta reconstruir o registro. Se o índice estiver inválido ou cheio, o núcleo passa para `uncertain`, preservando as propriedades e sem liberar uma gosma às cegas.

A alimentação da 1.6.46 continua: cada `ss:meteor_fragment` acrescenta 8 pontos à reserva (máximo 40), que é transferida como energia inicial à gosma, até 100. A alimentação não acelera a incubação.

## Visual
A geometria e as texturas atuais foram preservadas. O núcleo ainda usa `minecraft:geometry.full_block` e textura 16×16; a malha 3D Void Meteor ainda não foi importada. O plano visual é manter a mesma silhueta durante a incubação e intensificar as fissuras roxas e o brilho por estágio.

## Planejamento
- [Roteiro das nove fases](docs/PHASE_ROADMAP_PTBR.md)
- [Pesquisa dos quadrinhos aplicada às nove fases](docs/COMICS_ADAPTATION_ROADMAP_PTBR.md)
- [Fase 1 — meteoro e impacto](docs/phases/phase-1-meteors.md)
- [Fase 2 — núcleo e incubação](docs/phases/phase-2-incubation.md)

## Documentação da 1.6.47
- [Changelog](docs/releases/v1.6.47/CHANGELOG.md)
- [Relatório QA](docs/releases/v1.6.47/QA_REPORT.md)
- [Instalação](docs/releases/v1.6.47/README_PTBR.md)
- [Artefatos e hashes](docs/releases/v1.6.47/ARTIFACTS.md)
- [Patch incremental](patches/v1.6.47_from_v1.6.46/README.md)

**Limite de distribuição:** o ZIP-fonte completo e os pacotes instaláveis desta versão foram gerados e verificados, mas ainda não estão anexados como assets binários do GitHub. A conexão de repositório disponível permite editar arquivos de texto; ela não oferece upload de assets de Release ou Git LFS. O ZIP-fonte está sendo fornecido como arquivo nesta conversa. Testes Node com mocks não substituem execução real no Minecraft.
