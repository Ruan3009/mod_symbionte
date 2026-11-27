# Fase 3 — Nascimento, autonomia e uso de hospedeiros

Status: **em andamento na 1.6.55**.

## Identidade
- `ss:symbiote`: organismo rasteiro livre, nasce do núcleo e procura hospedeiros.
- `ss:venom`: forma humanoide/vinculada; não é o organismo livre e não executa a rotina independente de exploração/caça.

## Autonomia livre — 1.6.54
Sem hospedeiro, a gosma explora destinos curtos, procura alimentos quando precisa, procura abrigo/afasta-se de fogo e evade criaturas hostis. Energia crítica pausa exploração não urgente. Percepção ocorre a cada 20 ticks e impulsos curtos a cada 5; movimento não acelera relógios biológicos.

## Três dimensões independentes do hospedeiro — 1.6.55

### 1. Compatibilidade biológica
Determina estabilidade, stress e risco de rejeição. Não representa vontade nem utilidade. Um simbionte pode aceitar um hospedeiro de baixa compatibilidade como ferramenta temporária se a fome, personalidade e oportunidade justificarem.

### 2. Vontade e resistência
A vontade NPC é perfilada por espécie/classe e pode ser modificada no indivíduo por `ss:host_will`.
- Passivos: vaca 9, porco 11, ovelha 8, galinha 6, coelho 12 — controle normalmente rápido.
- Montarias e animais móveis: cavalo 24, burro 21, mula 22, camelo 28 — oferecem mais resistência, mas são úteis como transporte.
- Villager 75 e wandering trader 72.
- Monstros comuns (zombie, husk, drowned, skeleton, stray e outros perfis) contestam com mais força.
- Iron golem 89 e Warden 96 são hospedeiros de resistência de elite.
- Ender Dragon e Wither têm vontade 100 e `blocked: true`; são reservados para fase futura.
- O controle avançado de `minecraft:player` não é substituído e continua no fluxo elaborado de vontade/disputa existente.

Os valores são parâmetros de design do addon, não medidas canônicas do Minecraft.

### 3. Utilidade física
Perfil independente de mobilidade, força, durabilidade, sentidos, ataque, caça e modo de movimento.
- Cavalo: locomoção mais rápida.
- Peixe, golfinho, axolote e outros corpos aquáticos: direção tridimensional limitada.
- Lobos, raposas, felinos, aranhas e predadores: maior adequação à caça.
- Iron golem: força e ataque altos; corpo não orgânico e não pode ser consumido pelo simbionte.

Alterar vontade ou utilidade não modifica a compatibilidade biológica.

## Predação pelo corpo hospedeiro
Quando um NPC está dominado e o estado biológico justifica:
1. Seleciona presa de uma lista explícita de drops alimentares.
2. Pondera distância, valor nutricional, saúde do alvo e risco.
3. Move e orienta o corpo hospedeiro por steering/impulsos limitados.
4. Ataca usando a entidade hospedeira, não um Venom separado.
5. Registra sucesso de caça apenas quando a morte do alvo é confirmada.
6. Consome carne/peixe que cair usando o fluxo alimentar existente.

Presas terrestres iniciais: vaca, porco, ovelha, galinha, coelho e hoglin. Aquáticas: cod, salmon, tropical fish e pufferfish. Player, simbiontes, villagers e criaturas sem drop alimentar configurado são excluídos. A lista só cresce quando drops são confirmados.

## Parasitismo do próprio hospedeiro
Se a presa não estiver disponível e a fome ficar extrema, o simbionte pode consumir gradualmente um hospedeiro orgânico. Não é morte instantânea. O benefício nutritivo só é creditado quando o dano ao hospedeiro é confirmado pelo resultado do `Entity.applyDamage`; falha não concede alimento e mantém o acumulador para retry. Corpos não orgânicos podem ser usados fisicamente, mas não consumidos. Se o hospedeiro orgânico morrer, o simbionte é liberado e pode consumir os drops de carne.

## Personalidade aplicada à caça
- **Estratégico/manipulador:** conserva um corpo útil, avalia mobilidade e caça antes de sacrificar o hospedeiro; thresholds de sacrifício maiores.
- **Predatório:** procura alimento e caça com mais iniciativa.
- **Protetor/leal/empático:** conserva o hospedeiro e evita parasitismo letal enquanto houver alternativas.
- **Impulsivo/egoísta/agressivo:** aceita desgaste/sacrifício mais cedo quando a fome é crítica.

Personalidade muda prioridades e limiares; não substitui os requisitos biológicos. Um simbionte não escolhe consumir um hospedeiro útil enquanto há presa acessível e sua caça é viável.

## Familiaridade corporal
`hostKnowledge` persiste mastery, hunts, successes e lastUsedTick por tipo de corpo. O simbionte aprende com experiência de uso e caça. A Script API não dá acesso às memórias internas privadas da IA vanilla dos mobs; não copiamos literalmente essas memórias, usamos uma camada própria de familiaridade.

## Limites e próximas prioridades
- Ender Dragon/Wither bloqueados nesta fase.
- Animações de ataque específicas por espécie ainda não estão garantidas; movimento usa API pública de rotação/impulso e dano.
- Pathfinding físico complexo, montarias aquáticas/aéreas, estruturas/curiosidade e habilidades especiais (teleporte Enderman, sonic Warden) exigem desenvolvimento e teste futuro.
- Players continuam com controle avançado separado.

## QA 1.6.55
- 265 testes Node aprovados, 0 falhas em três execuções completas.
- 76 JS/MJS, 38 JSON e 147/147 referências de áudio.
- Testes cobrem separação compatibilidade/vontade/utilidade, perfis de hospedeiro, personalidades, caça, movimento, presas excluídas, sucesso confirmado e parasitismo transacional.
- Mocks não substituem teste de física, pathfinding, ataques e persistência dentro do Bedrock.

