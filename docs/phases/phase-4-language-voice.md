# Etapa 4A — Vocabulário, diálogo e identidade vocal do simbionte

Esta etapa é uma trilha formal dentro da **Fase 4 — Inteligência, personalidade e memória**. Não é uma fase de programação pura: inclui escrita de conteúdo, direção vocal, tratamento de áudio, regras de conversação e integração no addon.

## Base que já existe

- O addon possui **147 falas em português brasileiro** no manifesto de voz.
- Os arquivos são OGG Vorbis mono a 44,1 kHz.
- A voz atual foi sintetizada com eSpeak e tratada com EQ/compressão leves; não são gravações de um ator.
- A identidade está definida como voz masculina, grave, encorpada e levemente áspera, sem rosnado constante.
- Fala mental é direcionada ao hospedeiro; fala externa é espacial e audível a jogadores próximos.
- Há legendas como alternativa quando o áudio não toca.
- O sistema reconhece intenções por padrões e palavras-chave. Não é conversa livre e pode falhar diante de frases fora desses padrões.

Essa base é funcional para testes, mas ainda não é considerada a versão final da voz. O manifesto indica que a síntese ainda aguarda avaliação dentro do Bedrock.

## Objetivo

Fazer o simbionte soar como um indivíduo com personalidade, vocabulário e modo de falar próprios — não como uma coleção de frases aleatórias nem como um assistente genérico.

## Trabalho previsto

### 1. Guia de linguagem e vocabulário
- Definir o jeito de falar do Venom: escolha de palavras, ironia, humor, agressividade, curiosidade, impaciência e momentos de sinceridade.
- Separar a linguagem da gosma livre da linguagem do Venom ligado a um hospedeiro.
- Manter termos coerentes para simbionte, Klyntar, hospedeiro, vínculo, fome, energia, rejeição e controle.
- Evitar frases genéricas, repetições de bordões e falas que contradigam o que aconteceu no mundo.
- Variar a forma de se expressar sem perder a identidade verbal.

### 2. Personalidade verbal ligada à relação
- A mesma personalidade-base pode mudar de tom conforme confiança, respeito, conflito, compatibilidade e histórico com o hospedeiro.
- O simbionte deve lembrar experiências relevantes e não tratar todos os hospedeiros da mesma maneira.
- Elogios, provocações, proteção, discordância e obediência não podem ser escolhidos aleatoriamente: precisam combinar com a relação atual.
- A linguagem deve refletir o estado real: fome, medo, dor, ameaça, fraqueza ao fogo/som, descanso e disputa de controle.

### 3. Conversação e seleção de falas
- Melhorar reconhecimento de intenções e variações naturais de frases em português brasileiro.
- Separar pergunta, comentário espontâneo, aviso urgente, resposta e diálogo interno.
- Dar prioridade a alertas importantes; evitar que falas casuais interrompam avisos ou conversas.
- Criar cooldowns e memória recente para evitar repetição em sequência.
- Permitir silêncio: o simbionte não deve comentar tudo que acontece.
- Garantir que a legenda corresponda ao áudio e continue disponível se a reprodução falhar.
- Documentar os limites da conversa baseada em padrões; não prometer entendimento irrestrito de linguagem livre.

### 4. Identidade e qualidade vocal
- Revisar pronúncia, ritmo, pausas, entonação, intensidade e inteligibilidade em português brasileiro.
- Avaliar se a voz atual combina com a identidade grave/áspera descrita no manifesto, sem exagerar no rosnado.
- Melhorar e substituir falas sintetizadas quando a qualidade não for suficiente; preservar uma identidade vocal original, sem depender de imitação de ator específico.
- Diferenciar a entrega mental da externa sem transformar as duas em personagens diferentes.
- Testar volume, espacialização, distância, mixagem e legendas dentro do jogo.

## Critérios para considerar esta etapa concluída

1. Todas as falas e IDs do manifesto têm texto, áudio e legenda correspondentes.
2. Pronúncia e entonação são revisadas em Bedrock, não apenas validadas por existência de arquivo.
3. Não há repetição irritante em sequências comuns de jogo; cooldowns e prioridades são testados.
4. Respostas refletem estado, memória e vínculo, inclusive discordância e mudanças na relação.
5. A gosma livre e Venom ligado ao hospedeiro não compartilham automaticamente a mesma forma de falar.
6. Testes cobrem intenção, contexto, prioridade, silêncio, interrupção, áudio ausente e fallback de legenda.
7. A documentação distingue claramente falas sintetizadas de gravações humanas e registra limitações.

## Estado atual

**Parcialmente implementada; revisão de conteúdo e voz ainda pendente.** Existem falas, áudios, roteamento mental/externo, legendas e reconhecimento básico de intenção. Ainda falta revisar o vocabulário de ponta a ponta, aprofundar a conversa contextual, reduzir repetição e avaliar a qualidade auditiva no Bedrock.

## Relação com as outras fases

A escrita do vocabulário e o guia de identidade vocal podem ser preparados em paralelo, sem mudar o escopo da Fase 1. A integração profunda com memória, personalidade e relação acontece na Fase 4. A fase não precisa esperar a Fase 2 para começar a ser planejada, mas isso **não** significa avançar o marco oficial da Fase 1.
