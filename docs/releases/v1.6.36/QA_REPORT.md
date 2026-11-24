# QA — Symbiote Spider 1.6.36

- `npm test`: 125 aprovados, 0 falhas.
- `npm run check`: 66 JavaScript/MJS e 33 JSONs aprovados.
- Script API estável 2.11.0 / server-ui 2.3.0; min_engine 1.26.60.
- Testes novos cobrem estouro de colunas/caracteres, JSON corrompido, trava de overflow persistida, erro ao salvar a trava e simulação integrada de mais de 1.000 eventos de construção.
- 330 arquivos do Resource Pack byte a byte idênticos à 1.6.35, excluindo apenas o manifesto principal; o pack contém 331 arquivos no total; 147 OGGs e 144 PNGs íntegros.
- Nenhum recurso visual, item, habilidade ou áudio foi alterado.
- Patch 1.6.35 → 1.6.36 aplicado em cópia limpa: 479 arquivos comparados, 0 ausências, 0 extras e 0 diferenças; testes e checks passaram na cópia.
- Teste real no Bedrock Android pendente porque o aparelho do usuário está temporariamente indisponível.

## Limitação de segurança
Quando o limite é excedido, o sistema bloqueia todos os impactos para preservar marcas existentes. A trava exige manutenção explícita/auditoria para ser removida. Se até a gravação da trava falhar, a sessão atual segue bloqueada, mas o diagnóstico informa que a persistência ainda não foi confirmada.
