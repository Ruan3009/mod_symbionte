# Symbiote Spider — Minecraft Bedrock

Repositório de desenvolvimento do addon Symbiote Spider, separado do projeto Mark II.

## Versão atual
- **1.6.49 — Interactable Recovery & Core Integrity**
- Minecraft mínimo: **1.26.60**; APIs estáveis `@minecraft/server` 2.11.0 e `@minecraft/server-ui` 2.3.0.
- Testes Node.js: **208 aprovados, 0 falhas**.
- Verificação estrutural: **72 JS/MJS, 37 JSON e 147/147 referências de áudio**.
- Fase 1: implementação de código concluída; validação Bedrock real pendente.
- Fase 2: em andamento; interação, alimentação e recuperação segura agora estão ligadas pelo callback real do bloco.

## Auditoria e correções da 1.6.49
A auditoria encontrou que a função de alimentação existia, mas o evento real do bloco chamava apenas a inspeção. O clique/toque agora passa por uma rotina integrada para investigação, alimentação e reconciliação administrativa. Segurando `ss:meteor_fragment`, o núcleo assimila um item e persiste +8 de reserva até 40. A análise informa a reserva e a energia de nascimento prevista, limitada a 100.

O item `ss:symbiote_settings` funciona como Controle Symbiote no modo Criativo. Em núcleos `uncertain`, só repara falhas explicitamente ligadas ao índice mundial e após validar os dados biológicos e temporizadores. Índice malformado é preservado integralmente em `ss:meteor_core_block_index_backup_v1` antes de criar uma entrada mínima. Backup diferente nunca é sobrescrito. Índice cheio só remove registros de blocos carregados que comprovadamente deixaram de ser núcleos; coordenadas de chunks descarregados são mantidas.

Se houve tentativa de nascimento, a ferramenta procura apenas confirmar a gosma já marcada. Não cria uma segunda. Erros biológicos, identidade incompleta e timers contraditórios não são resetados automaticamente.

## Estado das fases
- [Roteiro das nove fases](docs/PHASE_ROADMAP_PTBR.md)
- [Pesquisa dos quadrinhos aplicada às nove fases](docs/COMICS_ADAPTATION_ROADMAP_PTBR.md)
- [Fase 2 — núcleo e incubação](docs/phases/phase-2-incubation.md)
- [Fase 5 — biologia e fraquezas](docs/phases/phase-5-biology.md)

## Documentação da 1.6.49
- [Changelog](docs/releases/v1.6.49/CHANGELOG.md)
- [Relatório de QA](docs/releases/v1.6.49/QA_REPORT.md)
- [Instalação](docs/releases/v1.6.49/README_PTBR.md)
- [Artefatos e hashes](docs/releases/v1.6.49/ARTIFACTS.md)
- [Patch incremental](patches/v1.6.49_from_v1.6.48/README.md)

## Limitações conhecidas
A recuperação não reconstitui núcleos cujo próprio bloco foi destruído por explosão/edição externa. Diagnóstico/exportação avançada do backup, reação do núcleo embrionário a fogo/som, limite de muitos núcleos e geometria 3D Void Meteor continuam pendentes. O núcleo ainda usa `minecraft:geometry.full_block` e textura 16×16.

Testes Node usam mocks. Não houve execução no Minecraft Bedrock Android 1.26.66.1 nesta sessão; interação real, persistência após reinício/chunk reload, efeitos e desempenho ainda precisam de validação in-game.
