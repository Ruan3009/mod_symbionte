# QA Report — v1.6.95

## Proveniência
Fonte completa: `SymbioteSpider_v1.6.94_Source.zip`, enviada pelo usuário.

## Resultado
- `npm test`: 665 aprovados, 0 falhas.
- `npm run check`: PASS.
- 130 arquivos JavaScript/MJS verificados e 42 JSONs parseados.
- BP/RP UUIDs, dependências e versões 1.6.95 alinhados.
- Script API estável 2.11.0 e UI 2.3.0 mantidas.
- 3.674/3.674 eventos, arquivos OGG e caminhos nas definições de som correspondentes.

## Proteção
- Validação considera todos os jogadores na mesma dimensão.
- O raio de 40 blocos aplica-se à borda exterior do impacto, não apenas ao centro.
- Dados de jogadores indisponíveis ou inválidos falham de forma conservadora.
- Impactos próximos são recusados antes da alteração do terreno.
- Jogador que se aproxima durante a escavação pausa a próxima edição e permite retomada.
- Marcas e flags antigas de proteção de blocos não bloqueiam impactos.

## Voz
- Oito gravações take 2 continuam alcançáveis e reproduzem em pitch/volume 1.0.
- O teste do Comunicador seleciona `venom_selected_take2_protect_01` (“Fique atrás de mim.”).
- 3.666 clipes eSpeak permanecem legados; conversão total ainda não feita.
- Nenhuma geração de voz paga foi iniciada.

## Limite
Nenhum teste de cliente Minecraft Android foi executado nesta sessão. Os testes automatizados não comprovam som audível, efeitos, colisões ou física em jogo.