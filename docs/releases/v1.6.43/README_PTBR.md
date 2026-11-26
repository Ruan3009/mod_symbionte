# Symbiote Spider 1.6.43 — Núcleo persistente e incubação

A 1.6.43 inicia a fase 2. Depois de um impacto, o meteoro agora deixa um núcleo persistente em vez de criar as gosmas imediatamente.

## Como funciona agora
- O núcleo guarda a espécie e o estado que o meteoro escolheu.
- Ele passa por quatro etapas: selado, despertando, ativo e pronto.
- A incubação dura cerca de cinco minutos de tempo de jogo em ambiente neutro; o bioma altera o ritmo.
- Quando o chunk descarrega, a incubação pausa. Ao voltar, continua do progresso salvo.
- Ao amadurecer, o núcleo tenta liberar uma gosma com sua identidade e estado corretos.
- A liberação usa um marcador único. Se o resultado ficar incerto, o sistema não cria outra gosma para tentar de novo.
- Use /scriptevent ss:investigate perto de um núcleo para ver o estágio e a porcentagem.

Fragmentos secundários continuam aparecendo. Mundos com uma liberação antiga em andamento mantêm a compatibilidade com o protocolo anterior.

## Estado das fases
- Fase 1: implementação concluída; teste no Minecraft real permanece pendente, mas não bloqueia o desenvolvimento.
- Fase 2: em andamento.
- Fase 3 em diante: continuam no roteiro, sem avanço automático.

## Validação
167 testes automatizados passaram; 70 scripts, 35 JSONs e 147 referências de áudio foram verificados. O patch foi aplicado sobre uma cópia limpa da 1.6.42 e reproduziu a fonte final. Isso não substitui teste dentro do Minecraft Bedrock Android 1.26.66.1.
