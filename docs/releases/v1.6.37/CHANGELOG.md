# Symbiote Spider 1.6.37 — Persisted Lock Diagnostics

A leitura da trava de saturação (`ss:meteor_build_marks_overflow`) agora ocorre antes da leitura da lista principal de marcações. Se o JSON principal estiver corrompido ou temporariamente indisponível, o diagnóstico ainda consegue informar que a trava global foi salva, sem liberar impactos.

Nenhuma mecânica, habilidade, modelo, textura, animação, item ou áudio foi alterado.

**Testes:** 127/127 aprovados; 66 JS/MJS; 33 JSONs. Foram acrescentados dois cenários: trava persistida + JSON corrompido, e trava persistida + falha de leitura. O teste real no Bedrock Android continua pendente.
