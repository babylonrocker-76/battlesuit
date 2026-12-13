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
- `vendor/babylon.glTF2FileLoader.js`: caricatore glTF di Babylon.js (stessa versione), incluso per lo stesso motivo.
- `assets/models/`: modelli 3D in formato GLB (Telai, droni Vael, casse, armi). Tutti CC0, fonti in `CREDITS.md`. Se i modelli non si caricano (per esempio aprendo `index.html` come file, senza server), il gioco torna alle forme base.
- `CREDITS.md`: autori e licenze dei modelli.
- `DESIGN.md`: documento di design (lore, ciclo di gioco, parti, armi, abilità).

## Comandi

WASD muoviti, Shift corri, Spazio salta, E interagisci, F sali/scendi dal Telaio, I inventario, K abilità, M mappa, B officina (alla base), H kit medico. A bordo: clic sinistro mani e braccia, clic destro spalle, Q schiena.
