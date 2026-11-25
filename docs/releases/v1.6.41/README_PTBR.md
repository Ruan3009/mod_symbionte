# Symbiote Spider 1.6.41 — recuperação de payload por entidade

A versão 1.6.41 continua a fase 1 e melhora a recuperação do conteúdo liberado após o impacto de um meteoro.

## O que mudou
- O plano de fragmentos e simbiontes é salvo antes de criar qualquer um deles.
- Cada fragmento e cada simbionte recebe uma entrada independente com ID exclusivo.
- A intenção de spawn é salva antes de chamar a API do Minecraft.
- Tags nas entidades permitem reconhecer uma criação que ocorreu antes de uma falha no checkpoint.
- Entradas incertas não são repetidas; outras entradas ainda pendentes continuam.
- O diagnóstico mostra o progresso e os resultados incertos.
- Diários de cratera da 1.6.40 continuam compatíveis; diários antigos já em `payload_started` não são repetidos.

## Limite importante
Não existe uma operação atômica para criar uma entidade e salvar o diário ao mesmo tempo. Se o jogo fechar entre o spawn e a aplicação/serialização da tag, aquela entrada pode ficar incerta ou faltar. O addon não arrisca criar uma duplicata para tentar adivinhar. Isso é at-most-once por entrada, não garantia exatamente-uma-vez.

## Instalação
Importe `SymbioteSpider_v1.6.41_PerEntityPayloadRecovery.mcaddon` e ative os dois packs no mundo. Faça backup do mundo antes de atualizar.

## Validação
- 142 testes automatizados passaram.
- 66 scripts e 33 JSONs passaram na checagem estrutural.
- 147/147 referências de áudio válidas.
- O Resource Pack foi preservado byte a byte, exceto pelo manifesto de versão.
- Ainda não houve execução dentro do Minecraft Bedrock Android 1.26.66.1; mocks não substituem teste real.

A fase 1 continua em andamento. A fase 2 ainda não começou.
