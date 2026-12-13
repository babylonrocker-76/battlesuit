# Crediti

## Modelli 3D (`assets/models/`)

Tutti i modelli sono di **Quaternius** ([quaternius.com](https://quaternius.com), [Patreon](https://www.patreon.com/quaternius)) e sono rilasciati con licenza **CC0 1.0 Universal** (pubblico dominio, [testo della licenza](https://creativecommons.org/publicdomain/zero/1.0/)). L'attribuzione non è obbligatoria, la diamo comunque.

| File | Origine | Uso nel gioco |
|---|---|---|
| `mech_George.glb`, `mech_Stan.glb`, `mech_Mike.glb`, `mech_Leela.glb` | [Animated Mech Pack](https://opengameart.org/content/animated-mech-pack) (Quaternius, marzo 2021) | Parti dei Telai: torsi TC-1/TC-3/TC-5, gambe bipedi, zampe dell'esapode, braccia; relitti dei Telai da esame e da addestramento |
| `drone_eye.glb` | [Sci-Fi Essentials Kit](https://opengameart.org/content/sci-fi-essentials-kit) (versione gratuita), `Enemy_EyeDrone` | Droni da ricognizione Vael |
| `walker_quad.glb` | Sci-Fi Essentials Kit, `Enemy_QuadShell` | Camminatori Vael abbattuti nel campo di detriti |
| `gun_rifle.glb`, `gun_sniper.glb`, `gun_revolver.glb`, `gun_pistol.glb` | Sci-Fi Essentials Kit, `Gun_*` | Armi impugnate dal Telaio (ingrandite) |
| `prop_crate.glb`, `prop_crate_l.glb`, `prop_barrel.glb`, `prop_cell.glb`, `prop_ammo.glb`, `prop_health.glb`, `prop_keycard.glb`, `prop_chest.glb`, `prop_dish.glb` | Sci-Fi Essentials Kit, `Prop_*` | Casse delle parti, risorse, kit medici, archivi dati, carico sparso |

### Modifiche ai file originali

- I mech sono stati messi in posa (posa `Idle` per torso e gambe, posa `Shoot` per le braccia, girate in avanti e specchiate per avere il lato sinistro e destro) e divisi per osso dello scheletro in parti separate: `*_torso`, `*_legs`, `*_leg` (una gamba sola), `*_armL`, `*_armR`. Ogni parte ha punti di attacco (nodi `parte__hip`, `__shL`, `__shR`, `__head`, `__hand`) che il gioco usa per assemblare il Telaio.
- Le texture sono state ridotte (1024 px per i mech, 512 px per gli altri) e salvate in JPEG dentro i GLB, per tenere il gioco leggero (circa 6 MB in tutto).
- La conversione è stata fatta con Blender 5.3 (modulo `bpy`).

Nessun modello riprende design di serie esistenti: i mech di Quaternius sono originali e lo stile resta quello "real robot" industriale del gioco.

## Motore

- [Babylon.js](https://www.babylonjs.com/) 9.37.2 e il suo caricatore glTF, licenza Apache 2.0.
