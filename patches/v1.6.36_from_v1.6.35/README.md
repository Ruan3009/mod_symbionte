# Patch 1.6.35 → 1.6.36

O patch requer a fonte completa 1.6.35. Não contém o Resource Pack binário completo; apenas o delta entre as versões.

No Linux/macOS/Termux:
```bash
unzip SymbioteSpider_Source_v1.6.35_MeteorSimulationCoverage.zip -d source-1.6.35
cd source-1.6.35
patch -p1 < PATCH_v1.6.36_from_v1.6.35.patch
cd SymbioteSpider_BP
npm test
npm run check
```

O patch foi aplicado em uma cópia limpa da 1.6.35. A árvore resultante foi comparada com a fonte 1.6.36: 479 arquivos, zero ausências, zero extras e zero diferenças. Testes e checagens passaram na cópia reconstruída.

Patch gzip SHA-256: `b1fdfd4dfcdc9b4b79bb6d59ee19038b8e93dc452c7765a9e2469b5be47d564e`.
