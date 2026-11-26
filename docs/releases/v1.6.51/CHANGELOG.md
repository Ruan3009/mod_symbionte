# Symbiote Spider 1.6.51 — Core Recovery, Load Budget & Void Meteor Model

## Recuperação redundante
- Snapshot por núcleo com dimensão, coordenadas, estágio e propriedades biológicas.
- Persistência transacional de snapshot e índice, com rollback se a segunda gravação falhar.
- Controle Symbiote no Criativo recupera núcleo removido por explosão/edição externa até 48 blocos, na dimensão atual.
- Restauração apenas na coordenada original, com chunk carregado e posição livre.
- Não sobrescreve blocos, não reinicia progresso/reserva e nunca repete nascimento tentado.

## Escalabilidade
- Máximo de 256 núcleos por mundo.
- Fila deduplicada por dimensão/coordenada.
- Até 16 núcleos processados por tick de jogo; bloco é reconsultado antes do trabalho.
- Diagnóstico apresenta fila, total processado, maior lote e maior atraso.

## Void Meteor
- Geometria com oito cuboides grandes, base plana e projeções irregulares; extensão 29×26×29 px.
- A mesma geometria permanece em todos os estágios.
- Sete atlas 128×128; rachaduras roxas e luminosidade crescem por estágio, com estado sterile apagado.
- Reconstrução a partir das três capturas do usuário; não é a malha Sketchfab original.

## Preservação
- Incubação, alimentação, fraquezas, reação embrionária, recuperação administrativa e proteção contra duplicatas mantidas.
- 147 OGGs byte a byte idênticos à 1.6.50.
- Nenhum arquivo anterior foi removido.
