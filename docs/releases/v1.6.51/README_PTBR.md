# Symbiote Spider 1.6.51 — instalação e resumo

1. Faça backup do mundo.
2. Importe o addon .mcaddon completo.
3. Ative Behavior Pack e Resource Pack no mundo.

## Recuperar núcleo perdido
No Criativo, use Controle Symbiote (ss:symbiote_settings) e escolha **Recuperar núcleo perdido (48 blocos)**. A recuperação procura snapshots na dimensão atual e só restaura na posição original, se o chunk estiver carregado e o espaço livre. Não substitui blocos, não reinicia progresso/reserva e não repete nascimento já tentado.

## Modelo
O núcleo usa oito cuboides grandes, base plana e projeções irregulares. A geometria é constante; as texturas de estágio intensificam as rachaduras roxas e a luminosidade.

## Escalabilidade
Até 256 núcleos por mundo, no máximo 16 processados por tick. Isso foi coberto por teste automatizado, não medido em Android.

## Validação
223 testes Node passaram. 72 JS/MJS e 38 JSON verificados; 147/147 referências de áudio. Minecraft real não foi executado nesta sessão.
