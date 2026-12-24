# Foresta di funghi luminosi

Una foresta fantasy di notte: un fungo gigante azzurro su una collinetta, decine di funghi più piccoli lungo la riva, alberi scuri e una nebbia viola illuminata da dietro.
Scena realizzata in Blender 5.3 con modellazione, materiali procedurali e Geometry Nodes, animata in loop.

![Foresta di funghi luminosi, animazione in loop](Renders/Mushroom-Forest-Loop.gif)

[Video in alta qualità (MP4)](Renders/Mushroom-Forest-Loop.mp4)

---

## Render statico

![Render statico della foresta](Renders/Static-Photo.png)

---

## Ispirazione

Questa scena è uno studio basato su un'immagine trovata su [StockCake](https://stockcake.com). L'obiettivo era riprodurne composizione, colori e atmosfera il più fedelmente possibile in 3D, usando la foto come sfondo della camera per allineare ogni elemento.

---

## Dettagli

| | |
|---|---|
| **Software** | Blender 5.3.1 |
| **Motore di render** | Cycles, con denoise |
| **Color management** | AgX, look Medium High Contrast |
| **Camera** | 35 mm, bassa e quasi orizzontale |
| **Render statico** | 1600 × 1280 |
| **Animazione** | 1200 × 960, 120 frame a 24 fps, 64 samples |

---

## Struttura della scena

| Collezione | Contenuto |
|---|---|
| `Camera-Luci` | Camera e tre luci |
| `Fungo` | Fungo principale e fungo medio, ognuno imparentato a un Empty |
| `Terreno` | Terreno, acqua ed erba |
| `Alberi` | Albero grande a destra, 15 alberi da 3 varianti e le loro foglie |
| `Funghi-Piccoli` | 3 modelli di partenza, 50 funghi posizionati sulla foto, quelli sparsi sulla riva e le spore |
| `Nebbia` | Cubo con volume che contiene tutta la scena |
| `Ciuffi` | Erba e felci usate dallo Scatter Tool |

---

## Come è fatta

### Fungo principale

- **Cappello e gambo**: un cerchio estruso e scalato anello per anello, poi Subdivision Surface.
- **Lamelle**: una sola lamella ripetuta 110 volte con Spin.
- **Filamenti e gocce**: curve Bezier con bevel, duplicate attorno al centro e rese irregolari con Randomize.

### Terreno e acqua

- Griglia 200 × 200 con le collinette modellate in Proportional Editing e un Displace per le irregolarità.
- L'acqua è un piano a quota zero: il canale nasce dalle zone basse del terreno.

### Scatter Tool

Erba e funghi sulla riva usano lo stesso strumento Geometry Nodes: si disegna una curva sul terreno e il modificatore la riempie con gli oggetti di una collezione, regolando densità, larghezza, scala e seed.

### Alberi

- Tronchi, rami e radici sono mesh con corteccia in rilievo. Le radici dell'albero grande seguono il pendio.
- Le foglie sono istanze di un solo rametto, distribuite dal modificatore `Foglie-Alberi` (quantità, scala e seed regolabili).

### Materiali

| Elemento | Tecnica |
|---|---|
| Cappelli | Voronoi Texture e Color Ramp collegati all'emissione, per le macchie luminose |
| Lamelle e filamenti | Emissione azzurra a bassa intensità, per non farla diventare bianca |
| Acqua | Superficie lucida (Roughness 0.12) con venature luminose: Voronoi Distance to Edge deformato da una Noise Texture |
| Corteccia | Noise Texture allungata in verticale collegata al Bump |
| Nebbia | Volume Scatter viola, densità 0.06, anisotropy 0.3 |

### Luci

| Luce | Tipo | Power | Ruolo |
|---|---|---|---|
| `Luce-Fondo` | Area | 9000 W | Controluce viola: stacca i tronchi dalla nebbia e crea i riflessi rosa sull'acqua |
| `Luce-Alto` | Area | 1500 W | Riempimento blu-viola dall'alto |
| `Luce-Fungo` | Point | 20 W | Rinforza l'azzurro attorno al fungo |

Il bagliore finale è un effetto **Bloom** applicato dal Compositor.

---

## Il loop

Tutto il movimento usa una sinusoide che compie un giro completo in 120 frame, così il frame 121 coincide con il primo:

```
Spore (Location Z)               0.08 * sin(frame/120 * 2π)
Lamelle (Emission Strength)      1.1 + 0.2 * sin(frame/120 * 2π)
Acqua (W della Noise Texture)    0.3 * sin(frame/120 * 2π)
```

---

## Struttura della cartella

```
Mushroom-Forest/
├── Mushroom-Forest-Alberi.blend    (scena completa)
├── Mushroom-Forest.blend           (versione prima di alberi e funghi piccoli)
├── README.md
└── Renders/
    ├── Mushroom-Forest-Loop.gif
    ├── Mushroom-Forest-Loop.mp4
    └── Static-Photo.png
```

---

## Prossimi passi

- [ ] Ammorbidire la riva in basso a sinistra
- [ ] Rendere più visibili le fibre sul gambo del fungo principale
- [ ] Azzurro più saturo su gambi e lamelle
- [ ] Spore divise in gruppi con movimenti sfasati
- [ ] Animazione a piena risoluzione

---

## Crediti

- **Immagine di riferimento**: StockCake
- **Erba e felci**: The Plant Library di BD3D
- **Alberi, funghi piccoli e spore**: generati con uno script Python scritto da Claude (Anthropic), che ha fornito anche la guida del progetto
