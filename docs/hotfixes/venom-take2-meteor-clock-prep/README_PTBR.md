# Hotfix preparatório — voz do Venom e relógio dos meteoros

## Estado e proveniência

Esta revisão foi construída sobre a fonte completa **v1.6.91** recuperada nesta sessão. O usuário mostrou capturas do Minecraft executando a **v1.6.94**. Como a fonte completa da 1.6.94 não estava disponível, esta alteração foi mantida como **overlay parcial**. Ela não é uma release 1.6.95 e não deve substituir o addon 1.6.94 instalado.

O objetivo foi corrigir o roteamento do áudio escolhido e o relógio persistente de meteoros sem produzir uma atualização completa que removesse funcionalidades intermediárias.

## Voz do Venom

O MP3 take 2 aprovado pelo usuário contém oito frases. Elas foram recortadas em oito OGGs Vorbis mono a 22,05 kHz e registradas no manifesto, nas definições ativas e no template de reconstrução do Resource Pack.

O diálogo do Venom agora só reproduz uma gravação take 2 quando existe um arquivo real para aquela frase. O fallback para a antiga voz eSpeak foi bloqueado no caminho do Venom; frases não gravadas permanecem em texto. A gravação selecionada mantém pitch e volume originais, e a legenda de chat é suprimida quando a chamada de reprodução é aceita para evitar uma segunda leitura sobreposta. O teste de áudio do Comunicador também usa uma das gravações aprovadas.

Os 3.666 OGGs anteriores permaneceram byte a byte iguais. Total após o overlay: 3.674 arquivos, dos quais oito são gravações da voz escolhida.

## Meteoros

A inicialização do relógio foi movida para o ciclo do agendador do jogo, com verificação por leitura após a gravação e retry quando a persistência não é confirmada. O diagnóstico aprofundado tenta também inicializar o relógio sob demanda quando é aberto.

## Chat por menção

A dependência estável da base continua em `@minecraft/server 2.11.0`. O evento de chat `chatSend` está na API pré-lançamento/beta, portanto esta revisão não trocou a dependência estável por uma API experimental. O Comunicador continua como canal compatível para conversa livre.

## Validação automatizada

- `npm test`: 660 testes aprovados, zero falhas.
- `npm run check`: aprovado.
- 130 arquivos JavaScript/MJS e 42 JSONs verificados.
- 3.674/3.674 arquivos OGG, manifesto e definições de som alinhados.
- Os 3.666 OGGs antigos foram comparados por SHA-256 e não tiveram alterações.

A reprodução em dispositivo Android ainda precisa ser ouvida no Minecraft; testes simulados não comprovam saída sonora no aparelho.
