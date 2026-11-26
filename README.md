# Symbiote Spider — Minecraft Bedrock

Repositório de desenvolvimento do addon Symbiote Spider, separado do projeto Mark II.

## Versão atual
- **1.6.44 — Interactable Meteor Core Block**
- Minecraft mínimo: **1.26.60**; APIs estáveis `@minecraft/server` 2.11.0 e `@minecraft/server-ui` 2.3.0.
- Testes automatizados Node.js: **175 aprovados, 0 falhas**.
- Verificação estrutural: **70 JS/MJS e 37 JSONs**; 147/147 referências de áudio.
- Fase 1: implementação concluída; validação no Bedrock real pendente externamente.
- Fase 2: em andamento.

## Mudança desta versão
Novos impactos agora deixam um **bloco-núcleo real** (`ss:meteor_core_block`), com propriedades persistentes próprias, em vez de uma entidade parada. Ele amadurece por estágios e só depois se transforma na gosma livre (`ss:symbiote`). O jogador investiga clicando com o botão direito no PC ou tocando no bloco no celular. A interação mostra estágio, porcentagem, espécie prevista e estado pretendido; não acelera a incubação.

O núcleo recebe um tick nativo a cada 20 ticks de jogo, mantém seu progresso em propriedades do próprio bloco, tem limite de 1 KB verificado e não pode ser deslocado por pistões. Entidades-núcleo da 1.6.43 continuam compatíveis como formato legado.

## Estado das fases
- [Roteiro das nove fases](docs/PHASE_ROADMAP_PTBR.md)
- [Fase 1 — meteoros e impacto](docs/phases/phase-1-meteors.md)
- [Fase 2 — núcleo e incubação](docs/phases/phase-2-incubation.md)
- [Fase 4A — vocabulário e voz](docs/phases/phase-4-language-voice.md)

## Documentação da 1.6.44
- [Changelog](docs/releases/v1.6.44/CHANGELOG.md)
- [Relatório QA](docs/releases/v1.6.44/QA_REPORT.md)
- [Instalação e resumo](docs/releases/v1.6.44/README_PTBR.md)
- [Artefatos e hashes](docs/releases/v1.6.44/ARTIFACTS.md)
- [Patch incremental](patches/v1.6.44_from_v1.6.43/README.md)

Os binários instaláveis, o ZIP-fonte completo e o overlay incremental são distribuídos como arquivos da release; o GitHub mantém a documentação, não um espelho integral dos binários. Testes Node e mocks não substituem execução dentro do Minecraft.
