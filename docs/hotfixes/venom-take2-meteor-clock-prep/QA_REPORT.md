# QA — overlay preparatório

## Base verificada

Fonte completa v1.6.91. A instalação exibida pelo usuário é v1.6.94; essa fonte completa não estava presente na sessão.

## Resultado

- 660 testes automatizados aprovados; zero falhas.
- Verificador estrutural aprovado.
- 130 arquivos JS/MJS sintaticamente válidos.
- 42 arquivos JSON parseados.
- BP/RP UUIDs, dependências e API estável preservados.
- 3.674/3.674 arquivos de voz relacionados ao manifesto e às definições.
- Template de reconstrução também registra os oito clipes adicionados.
- Os 3.666 OGGs do baseline mantidos byte a byte; nenhum hash divergente.
- Oito clipes do take 2 verificados por ffprobe como Vorbis, mono, 22.050 Hz.

## Testes de regressão adicionados/atualizados

- O áudio do Comunicador seleciona uma gravação aprovada do take 2.
- A gravação não passa por alterações de pitch ou volume.
- A legenda de chat é suprimida quando o áudio aprovado é aceito.
- Frases não gravadas do Venom não reproduzem o catálogo eSpeak antigo.
- O relógio dos meteoros é inicializado de forma adiada e valida a persistência.
- O diagnóstico aprofundado tenta inicializar o relógio sob demanda.

## Ainda não confirmado no cliente

- Reprodução audível no Minecraft Bedrock Android.
- Comportamento do narrador/acessibilidade do dispositivo.
- Agendamento automático real de meteoro ao longo de uma sessão de jogo.
- Compatibilidade deste delta com as alterações presentes na fonte 1.6.94.

Não distribuir como addon completo até portar as alterações para a fonte integral v1.6.94 e repetir a suíte.
