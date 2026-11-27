# Symbiote Spider 1.6.55 — Host Control, Predatory Use & Temporary Parasitism

## Controle de hospedeiros
- Introduz perfil de corpo separado da compatibilidade e vontade: mobilidade, força, durabilidade, sentidos, ataque, caça e modo de movimento.
- Vontade NPC é independente: animais passivos têm resistência muito baixa; villagers e monstros comuns contestam; iron golem e Warden têm resistência de elite.
- Ender Dragon e Wither bloqueados em registro/vínculo, reservados para fase futura.
- O controle avançado de `minecraft:player` permanece separado.

## Uso predatório do corpo
- Hospedeiro NPC dominado pode procurar presas terrestres/aquáticas, orientar e mover o próprio corpo por steering/impulsos curtos e atacar.
- Presas terrestres iniciais: cow, pig, sheep, chicken, rabbit, hoglin.
- Presas aquáticas: cod, salmon, tropical fish, pufferfish.
- Player, simbiontes, villagers e entidades sem drop alimentar definido são excluídos.
- Sucesso de caça só é registrado quando a morte da presa é confirmada.
- Carne/peixe caídos podem ser consumidos pela rotina de alimentação existente.

## Parasitismo do hospedeiro
- Se não houver presa e a fome ficar extrema, simbionte pode consumir gradualmente o hospedeiro orgânico.
- Corpos não orgânicos podem ser usados fisicamente, mas não consumidos.
- Fome/energia só são creditadas quando `Entity.applyDamage` confirma que o dano foi aceito; dano recusado não gera nutrição e conserva o acumulador para retry.
- Quando hospedeiro orgânico morre, vínculo termina e simbionte é liberado.

## Personalidade e memória
- Estratégico/manipulador conserva o corpo útil e prefere caçar antes de sacrificar.
- Predatório procura caçada/alimento com mais iniciativa.
- Protetor/leal/empático eleva limiar de sacrifício.
- Impulsivo/egoísta/agressivo aceita sacrifício mais cedo.
- `hostKnowledge` guarda familiaridade por tipo corporal (mastery, hunts, successes, lastUsedTick).
- Script API não expõe memórias internas privadas da IA vanilla; a familiaridade é memória própria do addon.

## Integridade
- Player, simbiontes e criaturas fora da lista de presas são excluídos.
- NPCs em disputa de controle não recebem steering/caça autónoma.
- Schema 8 e dados anteriores preservados; nenhum arquivo removido.
