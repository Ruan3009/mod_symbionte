# Fase 2 — estado da versão 1.6.51

**Status:** as três prioridades técnicas foram implementadas; validação real no Bedrock ainda pendente.

## Recuperação
Snapshots individuais por núcleo, transação com rollback, restauração no mesmo local, somente se chunk está carregado e espaço livre. Controle Symbiote exige Criativo e raio 48 blocos. Preserva progresso/reserva, não sobrescreve blocos e não repete spawn tentado.

## Carga
Máximo mundial 256; fila deduplicada por coordenada/dimensão; máximo 16 núcleos por tick. Teste com 40 núcleos cobre o limite, mas não FPS Android.

## Geometria
Oito cuboides grandes, base plana, extensão 29×26×29 px. Mesma geometria entre estágios. Sete atlas 128×128 intensificam fissuras roxas; sterile não brilha. Reconstrução baseada nas três capturas, não a malha original do Sketchfab.

## QA
223 testes aprovados; 72 JS/MJS e 38 JSONs; 147 OGGs preservados. Overlay da 1.6.50 recria a árvore 1.6.51 sem diferenças. Bedrock real não foi executado.
