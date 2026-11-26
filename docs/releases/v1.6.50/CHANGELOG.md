# Symbiote Spider 1.6.50 — Embryonic Flame & Sonic Response

- Chamas adjacentes ativas acumulam 22 pontos de exposição/s; aos 100, o núcleo entra em `sterile` permanentemente.
- A exposição cai 1,5/s quando a chama cessa; campfires extintos não contam.
- Lava, magma e temperatura isolada não contam como chama.
- Sino manual até 16 blocos: +14 de perturbação.
- Sonic Boom que atinge entidade com núcleo até 12 blocos: +40.
- A perturbação decai 0,35/s; a partir de 28, pausa incubação e temporizador de ruptura; a partir de 65, reporta severidade alta.
- Abaixo de 28, o ciclo retoma do progresso/temporizador persistido; som não mata embrião nem permite nascimento prematuro.
- Novo estágio e textura `sterile`, sem mudança de geometria.
- Núcleos legados marcados `sterile` continuam terminais e são contados nos diagnósticos.
- Preserva interação/alimentação/recuperação 1.6.49, 147 OGGs e proteção contra duplicatas.
- 218 testes aprovados, 0 falhas; 72 JS/MJS, 37 JSON, 147/147 áudios.
- Bedrock Android não foi executado nesta sessão; geometria 3D Void Meteor continua pendente.
