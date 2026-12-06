# Cyber Voxel City

Una città digitale fatta interamente di cubi: torri che si perdono nella nebbia, cascate di dati luminosi che scendono lungo gli edifici e un bagliore magenta all'orizzonte.
Scena procedurale realizzata in Blender 5.3 con Geometry Nodes, materiali procedurali e Compositor.

![Render orizzontale](Renders/4k-Render-Horizontal-Render.png)

<p align="center">
  <img src="Renders/Phone-Render.png" alt="Render verticale per smartphone" width="360">
</p>

---

## Ispirazione

Questa scena è una ricostruzione a scopo di studio, ispirata a un'illustrazione di **Rutger van de Steeg**, environment concept artist.

- ArtStation: [artstation.com/rutgervds](https://www.artstation.com/rutgervds)
- Instagram: [@rvtgrr](https://www.instagram.com/rvtgrr/)

L'opera originale e lo stile appartengono all'autore. Questo progetto è stato realizzato per capire come ottenere quell'atmosfera (cubi, nebbia volumetrica, luci al neon) con strumenti procedurali in Blender.

---

## Software

- Blender 5.3
- Motore di render: Eevee (raytracing e volumi attivi)
- Color management: AgX, look Medium High Contrast

---

## Struttura della scena

La scena è organizzata in collezioni:

| Collezione | Contenuto |
|---|---|
| Camera | Camera 18 mm, inquadratura dal basso con leggera inclinazione |
| Terreno | `Pavimento` e `Soffitto` (stesso sistema di blocchi, il soffitto è capovolto e scalato x4) |
| Torri | `Torri_GN`: torri con dettagli a cubetti ai lati di una strada centrale |
| Cascate | `Cascata`: cascate di cubi luminosi generate automaticamente sulle torri |
| Fluttuanti | `Fluttuanti_GN`: cubi sospesi, quasi tutti scuri, pochi luminosi |
| Luci | `Luce_Orizzonte`: area light magenta in fondo alla strada |
| Omino | Sagoma per dare la scala della città |
| Atmosfera | `Nebbia`: box con volume per la nebbia viola |

---

## Come è fatta

### Geometry Nodes

**Pavimento e soffitto**
- Griglia di 121 × 121 punti (un punto ogni 10 m) con un cubo su ogni punto.
- Larghezza casuale (7–12 m) e altezza guidata da una Noise Texture, per avere zone alte e zone basse.
- Circa il 15% dei blocchi viene eliminato per creare dei buchi.
- Il soffitto usa una copia indipendente dell'albero, ruotata di 180° e scalata x4.

**Torri**
- Punti distribuiti con Poisson Disk (distanza minima 70 m).
- Una strada centrale viene svuotata eliminando i punti con |X| < 35.
- Ogni torre è un parallelepipedo con dimensioni casuali (base 20–50 m, altezza fino a 450 m).
- Le pareti vengono coperte di cubetti di dimensioni diverse (Realize Instances → Distribute Points on Faces → Instance on Points), per una sagoma irregolare.

**Cascate di cubi luminosi**
- Partono dagli stessi punti delle torri: ne viene tenuto circa il 30%.
- Ogni cascata viene spostata sulla parete della torre rivolta verso la strada (Sign della X × -25 m).
- Su ogni punto viene creata una linea verticale di punti, poi tre regole basate sull'altezza Z:
  - Allargamento: in basso i cubi si allargano fino a 25 m, in alto 3 m.
  - Diradamento: in alto viene eliminato fino all'85% dei cubi.
  - Dimensione: cubi grandi alla base, piccoli in cima.

**Cubi sospesi**
- 1500 punti casuali nello spazio sopra la città.
- Un Random Value Boolean decide quali cubi sono luminosi (4%), un nodo Not assegna tutti gli altri ai cubi scuri.

### Materiali

| Materiale | Tecnica |
|---|---|
| `Blocco_Scuro` | Superficie scura e lucida (Metallic 0.4, Roughness 0.25) con linee luminose procedurali: Fraction della posizione per le linee, Noise Texture per accenderle solo a zone, Normal per tenerle solo sulle pareti verticali |
| `Cubo_Luce` | Vetro smerigliato luminoso: Emission Strength guidata da Layer Weight (Facing), più luminoso al centro e più scuro sui bordi |
| `Nebbia_Volume` | Principled Volume viola, densità 0.002, anisotropy 0.3 |
| `Silhouette` | Nero opaco per l'omino in controluce |

### Luci e atmosfera

- Sfondo del World con una sfumatura dal viola chiaro all'orizzonte al quasi nero in alto.
- Area light magenta (`ff4fc8`) di 600 × 150 m in fondo alla strada, rivolta verso la camera: illumina la nebbia da dietro e crea il bagliore all'orizzonte.

### Compositor

```
Render → Bloom → Lens Distortion → Color Balance → Vignette → Output
```

- Bloom per l'alone delle cascate e delle linee.
- Lens Distortion con Dispersion 0.02 per l'aberrazione cromatica.
- Color Balance: ombre verso il viola, luci verso l'azzurro.
- Vignette per portare lo sguardo verso il centro.

---

## Struttura della cartella

```
Cyber-Voxel-City/
├── Cyber-Voxel-City.blend
├── README.md
└── Renders/
    ├── 4k-Render-Horizontal-Render.png
    └── Phone-Render.png
```

---

## Come aprire il progetto

1. Apri `Cyber-Voxel-City.blend` con Blender 5.3 o successivo.
2. I parametri principali (densità, seed, probabilità) si modificano dai nodi di ogni oggetto nella scheda Geometry Nodes.
3. Premi `F12` per il render: il Compositor viene applicato automaticamente.

---

## Prossimi passi

- [ ] Animazione in loop delle cascate con Scene Time
- [ ] Pannelli di vetro semitrasparenti su alcune torri
- [ ] Trasformare la distribuzione delle torri in un Node Group condiviso tra `Torri_GN` e `Cascata`
- [ ] Versione con render in Cycles per confronto
