# Symbiote Spider 1.6.45 — Environmental Incubation & Rupture Sequence

Continuação da fase 2. O núcleo passa a reagir às condições atuais do local e tem uma sequência de ruptura antes do nascimento da gosma.

## Incubação ambiental
- A cada tick nativo, o sistema consulta o bioma atual na posição do bloco.
- Água líquida nos seis blocos adjacentes desacelera a incubação (fator 0,65).
- Fontes ativas de calor reconhecidas nos seis blocos adjacentes aceleram moderadamente (fator 1,12).
- O modificador do bioma continua ativo; o fator final é limitado entre 0,35 e 1,5.
- Nível de luz é registrado, persistido e exibido na investigação, mas não afeta o progresso nesta versão.
- As leituras ambientais são atualizadas enquanto o núcleo está carregado; chunk descarregado continua pausando o progresso.

## Aparência por etapa e ruptura
- A mesma forma cúbica é preservada. Texturas mantêm a identidade do núcleo e intensificam fissuras/brilho conforme amadurece.
- Novo estado `rupturing` e textura `meteor_core_rupturing.png`.
- Ao atingir 100%, o bloco passa por `ready` e depois `rupturing`, com cerca de três segundos até a liberação da gosma.
- Efeitos de transição incluem partículas e sons de estágio; a entidade livre `ss:symbiote` só nasce no término da ruptura.
- Emissão de luz graduada por estágio, limitada a 7.

## Investigação
Botão direito no PC ou toque no celular continua chamando a interação direta do bloco. A análise agora informa bioma atual, água e calor próximos, nível de luz e taxa efetiva de incubação, além do perfil/estado/estágio. A interação continua informativa: não consome itens e não avança o progresso.

## Integridade e compatibilidade
Entidades `ss:meteor_core` de mundos da 1.6.43 continuam tratadas pelo caminho legado. Propriedades por bloco, índice, limite de armazenamento, fluxo at-most-once e reconciliação persistente de liberação foram mantidos.

## Testes e limites
- `npm test`: **180 aprovados, 0 falhas**.
- `npm run check`: **70 JS/MJS**, **37 JSONs**, manifests/dependências e **147/147** referências de áudio verificados.
- Não houve execução no Minecraft Bedrock Android nesta sessão; Node/mocks não provam persistência do motor, renderização, áudio, ticks nativos nem desempenho real.

## Limite visual conhecido
O núcleo ainda usa `minecraft:geometry.full_block` com texturas 16×16. Esta versão aprimora as fissuras e os estágios, mas não importa a malha 3D externa compartilhada. A geometria customizada permanece uma tarefa visual separada.

Fase 2 continua em andamento.
