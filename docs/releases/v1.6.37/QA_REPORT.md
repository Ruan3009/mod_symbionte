# QA — Symbiote Spider 1.6.37

- `npm test`: 127 aprovados, 0 falhas.
- `npm run check`: 66 JavaScript/MJS e 33 JSONs aprovados.
- Script API estável 2.11.0 / server-ui 2.3.0; min_engine 1.26.60.
- Testes novos cobrem a trava persistente salva mesmo se o JSON principal estiver corrompido ou temporariamente ilegível.
- Nesses cenários `safeForImpacts` permanece falso, `saturated` e `overflowPersisted` continuam verdadeiros se a trava separada puder ser lida, e os dados antigos não são sobrescritos.
- 330 arquivos do RP além do manifesto principal byte a byte idênticos à 1.6.36; o pack tem 331 arquivos; 147 OGGs e 144 PNGs íntegros.
- Nenhum recurso visual, item, habilidade ou áudio foi alterado.
- Patch 1.6.36 → 1.6.37 aplicado em cópia limpa: 489 arquivos comparados, 0 ausências, 0 extras e 0 diferenças; 127 testes e checks passaram.
- ZIP-fonte extraído e testado: 489 arquivos idênticos à fonte; 127 testes e checks passaram.
- Teste real no Bedrock Android 1.26.66.1 pendente porque o aparelho do usuário está temporariamente indisponível.

## Limite
Os testes integrados importam o módulo real com uma Script API simulada. Eles não executam o motor do Minecraft, nem comprovam persistência real no aparelho, efeitos visuais/sonoros ou desempenho móvel.
