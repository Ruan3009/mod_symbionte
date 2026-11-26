# Symbiote Spider — Minecraft Bedrock

Repositório de desenvolvimento do addon Symbiote Spider, separado do projeto Mark II.

## Versão atual
- **1.6.45 — Environmental Incubation & Rupture Sequence**
- Minecraft mínimo: **1.26.60**; APIs estáveis `@minecraft/server` 2.11.0 e `@minecraft/server-ui` 2.3.0.
- Testes automatizados Node.js: **180 aprovados, 0 falhas**.
- Verificação estrutural: **70 JS/MJS e 37 JSONs**; 147/147 referências de áudio.
- Fase 1: implementação concluída; validação no Bedrock real pendente externamente.
- Fase 2: em andamento.

## Mudança desta versão
O núcleo (`ss:meteor_core_block`) agora acompanha o ambiente atual durante a incubação: consulta o bioma, verifica água líquida e fontes de calor nos seis blocos adjacentes. Água próxima desacelera o processo (×0,65); fonte de calor ativa próxima acelera moderadamente (×1,12). A luz é registrada e exibida na análise, mas ainda não altera o progresso.

Ao atingir 100%, o núcleo passa por `ready` e `rupturing`: a casca começa a se romper e a gosma livre `ss:symbiote` só nasce ao final de aproximadamente três segundos. O brilho varia por estágio e fica limitado a 7. O jogador investiga com botão direito no PC ou toque no celular; a análise informa bioma, água/calor, nível de luz e ritmo efetivo, sem acelerar a incubação.

O armazenamento individual de 1 KB, o tick nativo a cada 20 ticks, o índice de núcleos, a proteção contra duplicatas e a compatibilidade com as entidades-núcleo legadas da 1.6.43 foram preservados.

**Limite visual conhecido:** o núcleo ainda usa `minecraft:geometry.full_block` e texturas 16×16. As fissuras e os estágios foram refinados, mas a malha 3D da referência externa ainda não foi importada.

## Estado das fases
- [Roteiro das nove fases](docs/PHASE_ROADMAP_PTBR.md)
- [Fase 1 — meteoros e impacto](docs/phases/phase-1-meteors.md)
- [Fase 2 — núcleo e incubação](docs/phases/phase-2-incubation.md)
- [Fase 4A — vocabulário e voz](docs/phases/phase-4-language-voice.md)

## Documentação da 1.6.45
- [Changelog](docs/releases/v1.6.45/CHANGELOG.md)
- [Relatório QA](docs/releases/v1.6.45/QA_REPORT.md)
- [Instalação e resumo](docs/releases/v1.6.45/README_PTBR.md)
- [Artefatos e hashes](docs/releases/v1.6.45/ARTIFACTS.md)
- [Patch incremental](patches/v1.6.45_from_v1.6.44/README.md)

Os binários instaláveis, o ZIP-fonte completo e o overlay incremental são distribuídos como arquivos da release; o GitHub mantém a documentação, não um espelho integral dos binários. Testes Node e mocks não substituem execução dentro do Minecraft.
