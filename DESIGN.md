# BATTLESUIT: Caduta Orbitale
Documento di design · v0.1 · prototipo in Babylon.js

Gioco di sopravvivenza e costruzione in prima persona, ambientato sulla Terra durante un'invasione aliena, nel genere "real robot": i mecha sono macchine industriali e militari, costruite e riparate pezzo per pezzo, non supereroi.

> Nota sui diritti: il gioco si ispira all'atmosfera delle grandi saghe mecha anni '80 (guerra spaziale, rottami che piovono dall'orbita, giovani piloti-ingegneri), ma lore, nomi, fazioni, navi e design dei mecha sono originali. Questo permette di sviluppare e pubblicare il gioco senza problemi di licenza.

---

## 1. Lore

**Anno 2091.** Undici anni fa un enorme relitto alieno caduto nel Pacifico ha regalato all'umanità la tecnologia dei reattori a fusione compatti. Da lì sono nati i **Telai Corazzati** (i "mecka" nel gergo dei cadetti): esoscheletri giganti, modulari, alti 6-9 metri, pilotati da un solo operatore.

La **Coalizione Terrestre Unificata (CTU)** ha usato quegli anni per costruire il **Bastione Orbitale Lyra**, una fortezza ad anello in orbita bassa. Poi è arrivata la **Marea**: la flotta biomeccanica dei **Vael**, una civiltà nomade che "raccoglie" i mondi che hanno toccato la propria tecnologia.

**L'apertura.** Il protagonista è un cadetto dell'**Accademia Tecnica Corazzata "Aquila"**, formato come pilota-ingegnere: sa progettare, assemblare, riparare e modificare i Telai. È a bordo del trasporto **Albatros C-9 "Grifone-3"** per l'esame finale: consegnare e collaudare un Telaio in una base di frontiera. Durante il volo i Vael attaccano. Il Bastione Lyra esplode in orbita e una pioggia di rottami incandescenti investe l'atmosfera. Un frammento colpisce il Grifone-3, che precipita.

Il cadetto si risveglia tra i rottami. È l'unico sopravvissuto. Le comunicazioni sono morte, il cielo è attraversato da scie di detriti, e nella zona girano i droni da ricognizione dei Vael.

**Temi:** sopravvivenza, ingegno, costruire qualcosa di grande con pezzi di scarto, diventare pilota "sul campo" senza diploma.

## 2. Struttura: tre parti

Il gioco è diviso in tre parti, che si alternano in un unico ciclo. La parte principale è la terza.

| Parte | Visuale | Cosa fa il giocatore | Peso nel gioco |
|---|---|---|---|
| 1. Esplorazione a piedi | Prima persona, a piedi | Esplora relitto e zone, raccoglie oggetti, risorse, parti e archivi dati, sceglie la base | Introduzione e raccolta |
| 2. Hangar | Officina alla base, Telaio sulla piattaforma | Costruisce, ripara e modifica il Telaio: slot, energia del reattore, carico, ottimizzazioni, abilità | Preparazione |
| 3. A bordo del Telaio | Cockpit in prima persona | Si muove nel mondo con il Telaio, combatte, recupera parti più grandi | Parte principale |

Il passaggio tra le parti: si raccolgono parti a piedi, si torna in hangar a montarle, si sale a bordo con F e si esce in missione. Le parti più pesanti e i nemici più forti si affrontano solo a bordo, così il gioco spinge sempre di più verso la terza parte.

### Il cockpit (parte 3)

Il cockpit deve far capire subito lo stato del Telaio e delle armi, senza aprire menu.

| Elemento | Posizione | Cosa mostra |
|---|---|---|
| Telaio della cabina | Bordi dello schermo | Montanti del vetro, effetto di guida dall'interno |
| Mirino e aggancio | Centro | Mirino; riquadro sul bersaglio con distanza e integrità |
| Bussola | In alto | Direzione, obiettivi, base |
| Stato del Telaio | Sinistra | Sagoma con le parti montate e la loro integrità, armatura, velocità attuale e massima |
| Energia | Sinistra | Carico del reattore e condensatore delle armi a energia, che si ricarica con l'energia avanzata dal reattore |
| Armi | In basso | Tre gruppi (clic sinistro: mani e braccia; clic destro: spalle; Q: schiena) con nome, tipo e ricarica di ogni arma |
| Radar | In basso a destra | Droni e base nel raggio di 200 m |

**Energia in combattimento.** Le armi a energia (laser, plasma, rotaia, particelle, EMP) consumano il condensatore. Il condensatore si ricarica più in fretta se il reattore ha margine, quindi in hangar conviene non riempire il reattore fino al limite.

## 3. Ciclo di gioco

1. **Esplora** in prima persona il relitto e le zone vicine (rovine urbane, deposito militare, campo di detriti orbitali).
2. **Raccogli** oggetti (attrezzi, kit medici, archivi dati), **risorse** (rottami, componenti elettronici, celle energetiche) e **parti di Telaio**.
3. **Scegli una base** fra tre siti, ognuno con un vantaggio diverso.
4. **Ripara e modifica** le parti in officina: arrivano danneggiate e vanno rimesse in sesto.
5. **Assembla** il Telaio rispettando slot, carico e bilancio energetico del reattore.
6. **Pilota** il Telaio, abbatti i droni, recupera parti migliori e torna in officina.
7. **Fai crescere** il cadetto: esperienza, punti abilità, archivi dati che sbloccano nuove ricerche.

Campagna futura: segnali di altri sopravvissuti, difesa della base, avamposti Vael, Telai nemici, scelta del luogo in cui ricongiungersi alla CTU.

## 4. Sito della base

| Sito | Vantaggio | Svantaggio |
|---|---|---|
| Hangar dell'aeroporto | Riparazioni -25% di rottami (banco attrezzi intatto) | Esposto, lontano dal campo di detriti |
| Bunker nella collina | Raffreddamento geotermico: +10% energia al reattore | Lontano dal deposito militare |
| Stazione di pompaggio | Posizione centrale: +20% esperienza dalle attività in officina | Nessun bonus tecnico |

## 5. Il Telaio: parti e slot

| Slot | Opzioni | Note |
|---|---|---|
| Torso | Torsi con reattore nucleare integrato | Fornisce l'energia e decide cosa si può montare |
| Gambe | Bipede, Esapode, Cingoli | Determinano carico massimo, velocità e altezza del pilota |
| Braccio sx / dx | Manipolatore, Pinza idraulica, Braccio-arma | Solo il Manipolatore può impugnare un'arma |
| Arma mano sx / dx | Armi impugnate | Serve un Manipolatore sullo stesso lato |
| Spalla sx / dx | Lanciatori leggeri o pesanti | I lanciatori pesanti richiedono un torso con attacchi pesanti |
| Schiena | Armi speciali e sistemi a energia | Solo sui torsi con attacco dorsale |

**Regole di montaggio**
- Requisiti minimi per accendere il reattore: torso, gambe, due braccia.
- **Energia:** la somma dei consumi di tutte le parti deve restare sotto la potenza del reattore del torso (abilità e base la aumentano).
- **Carico:** il peso di torso, braccia e armi non deve superare la portata delle gambe.
- **Condizione:** una parte sotto il 70% di integrità va riparata prima del montaggio.
- **Requisiti di abilità:** alcune parti pesanti richiedono abilità specifiche.

### Torsi (reattore integrato)
| Torso | Reattore (EN) | Peso | Spalle | Schiena | Armatura |
|---|---|---|---|---|---|
| TC-1 "Cassone" (da lavoro) | 100 | 30 | leggere | no | 40 |
| TC-3 "Ariete" (assalto) | 160 | 42 | pesanti | sì | 70 |
| TC-5 "Sentinella" (comando) | 230 | 50 | pesanti | sì | 60, sensori avanzati |

### Gambe
| Tipo | Portata | Velocità | Consumo | Peso | Altezza |
|---|---|---|---|---|---|
| Bipede "Passo-7" | 140 | alta | 22 | 30 | 7 m |
| Esapode "Scarabeo" | 190 | media, molto stabile | 30 | 38 | 5,5 m |
| Cingoli "Talpa" | 240 | bassa | 26 | 45 | 5 m |

### Braccia
| Tipo | Consumo | Peso | Funzione |
|---|---|---|---|
| Manipolatore M-2 | 8 | 10 | Impugna armi, lavori fini |
| Pinza idraulica | 10 | 14 | Corpo a corpo, sollevamento |
| Braccio-cannone AC-20 | 20 | 18 | Autocannone integrato |
| Braccio-lanciafiamme | 16 | 16 | Corto raggio |

### Armi impugnate (mani)
| Arma | Tipo | Danno | Cadenza | Consumo | Peso |
|---|---|---|---|---|---|
| Mitragliatrice MG-12 | balistica | 8 | molto alta | 6 | 8 |
| Shotgun "Tuono" | balistica, rosa | 6x8 | bassa | 5 | 9 |
| Fucile laser LR-4 | energia | 22 | media | 24 | 7 |
| Fucile al plasma PX | energia | 40 | bassa | 34 | 11 |
| Cannone rotante "Vortice" | balistica | 10 | altissima | 14 | 18 |

### Spalle (lanciatori)
| Arma | Classe | Danno | Note | Consumo | Peso |
|---|---|---|---|---|---|
| Pod razzi R-6 | leggera | 30 | tiro diretto, salve da 6 | 6 | 10 |
| Missili a ricerca "Falco" | leggera | 35 | inseguono il bersaglio puntato | 12 | 12 |
| Missili termici "Vipera" | leggera | 30 | agganciano la fonte di calore più vicina | 10 | 11 |
| Lanciatore a sciame | pesante | 12x12 | micro-missili a ricerca | 18 | 20 |
| Mortaio pesante | pesante | 90 | tiro parabolico | 8 | 22 |

### Schiena (armi speciali)
| Arma | Danno | Note | Consumo | Peso |
|---|---|---|---|---|
| Cannone a rotaia "Lancia" | 160 | colpo perforante | 60 | 26 |
| Cannone a particelle | 120 | raggio continuo | 75 | 24 |
| Obice da 120 mm | 140 | area | 12 | 30 |
| Proiettore EMP | 50 | stordisce i droni | 40 | 14 |
| Generatore di scudo | n/a | riduce i danni del 40% | 50 | 16 |

## 6. Abilità del cadetto

Si ottiene 1 punto abilità ogni 100 punti esperienza (raccolta, riparazioni, assemblaggio, combattimento). Il cadetto parte con 2 punti grazie all'addestramento. Alcune abilità vanno prima **ricercate** trovando un archivio dati nel mondo, poi **addestrate** spendendo punti.

| Ramo | Abilità | Livelli | Effetto | Ricerca richiesta |
|---|---|---|---|---|
| Pilotaggio | Guida del Telaio | 3 | +10% velocità del Telaio per livello | no |
| Pilotaggio | Controllo del rinculo | 2 | +12% cadenza di tiro per livello | no |
| Costruzione | Ingegneria strutturale | 3 | +10% portata delle gambe per livello | no |
| Costruzione | Montaggio pesante | 1 | Permette armi pesanti su spalle e schiena | Manuale armi pesanti |
| Riparazione | Saldatura da campo | 3 | -20% costo delle riparazioni per livello | no |
| Riparazione | Diagnostica | 1 | Le parti recuperate hanno +15% di integrità | no |
| Modifica | Overclock | 2 | Una parte ottimizzabile per livello (-20% consumo) | Archivio elettronica militare |
| Modifica | Corazza rinforzata | 2 | +15% armatura per livello | no |
| Reattoristica | Gestione del reattore | 3 | +10% potenza del reattore per livello | Manuale reattori a fusione |
| Sopravvivenza | Recupero rottami | 2 | +50% risorse raccolte per livello | no |
| Sopravvivenza | Atletica | 2 | +15% velocità a piedi per livello | no |

## 7. Prototipo attuale (cosa c'è)

- Sequenza di apertura e schianto.
- Mondo di circa 800 x 800 m con relitto, rovine urbane, deposito militare, campo di detriti orbitali, tre siti per la base.
- Movimento in prima persona (WASD, mouse, corsa, salto), interazione, bussola, mappa.
- Inventario, risorse, archivi dati, diario degli obiettivi.
- Officina alla base con slot, energia, carico, riparazione, overclock, anteprima 3D del Telaio.
- Albero delle abilità con ricerca e addestramento.
- Cockpit in prima persona con HUD: stato delle parti, energia e condensatore, armi per gruppi con ricarica, aggancio del bersaglio, radar.
- Droni Vael come bersagli.
- Modelli 3D glTF (CC0, vedi `CREDITS.md`): Telai assemblati da parti vere (torsi, gambe bipedi, esapode, braccia, armi impugnate), droni Vael, casse e risorse, relitti dei Telai. Se i modelli non si caricano il gioco usa le forme base.

## 8. Prossimi passi proposti

1. Droni che reagiscono e attaccano, salute del Telaio e riparazioni sul campo.
2. Salvataggio della partita.
3. Audio e musica; modelli 3D veri anche per il Grifone-3, i cingoli, i lanciatori da spalla e le armi dorsali (oggi ancora forme base).
4. Seconda area e primo Telaio nemico Vael.
5. Costruzione di moduli della base (generatore, radar, gru).
