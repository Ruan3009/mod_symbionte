# Symbiote Spider 1.6.54 — Free Goo Roaming & Scavenging

- Quando não há hospedeiro alvo válido, `ss:symbiote` passa a explorar superfícies curtas verificadas.
- Procura alimento caído somente quando fome/energia justificam; consumo usa o fluxo biológico existente.
- Fogo/exposição crítica prioriza deslocamento para superfície segura.
- Hostis da família `monster` provocam evasão, sem ataque automático por proximidade.
- Energia crítica pausa exploração não urgente.
- Perturbação sônica acima do limiar pausa a locomoção.
- Percepção a cada 20 ticks; steering curto a cada 5 ticks. Movimento não avança fome/energia/idade/memória.
- `ss:venom` permanece forma humanoide/vinculada; não recebe IA de criatura livre.
- Fase 2 concluída em nível de implementação na 1.6.53; validação Bedrock externa não bloqueia fase 3.
- 246 testes Node aprovados, 0 falhas; 74 JS/MJS, 38 JSON, 147/147 referências de áudio.
