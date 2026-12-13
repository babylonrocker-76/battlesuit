# Battlesuit: Caduta Orbitale

Prototipo di gioco mecha in prima persona, fatto con Babylon.js 9.37.2. Gira nel browser.

## Avvio con Docker

```bash
docker compose up --build
# oppure
docker build -t battlesuit .
docker run --rm -p 8080:80 battlesuit
```

Poi apri http://localhost:8080 nel browser (serve tastiera e mouse).

## Avvio senza Docker

```bash
python3 -m http.server 8080
```

## File

- `index.html`: tutto il gioco (scena, logica, interfaccia).
- `vendor/babylon.js`: motore Babylon.js incluso, così il container funziona anche offline. Se manca, la pagina lo carica dal CDN jsdelivr.
- `DESIGN.md`: documento di design (lore, ciclo di gioco, parti, armi, abilità).

## Comandi

WASD muoviti, Shift corri, Spazio salta, E interagisci, F sali/scendi dal Telaio, I inventario, K abilità, M mappa, B officina (alla base), H kit medico. A bordo: clic sinistro mani e braccia, clic destro spalle, Q schiena.
