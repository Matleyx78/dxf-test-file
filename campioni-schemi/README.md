# Schemi d'esempio

Quattro disegni DXF R2000 inventati, per provare la lettura degli schemi di
[Tecnigrafo](https://github.com/Matleyx78/tecnigrafo) (tappa 3.0). CC0 1.0, come il resto
del repository. Li ha scritti uno script, non AutoCAD: non servono a confrontare la
scrittura dei DXF.

| File | Contenuto |
|---|---|
| `schemi-elettrico.dxf` | un nastro con uno spintore, `=A1+Q1`: foglio 1 (potenza e 24 V) e foglio 2 (comando), affiancati nello spazio modello |
| `schemi-pneumatico.dxf` | lo stesso spintore, `=A1+M1`: foglio 3 |
| `schemi-cilindro.dxf` | un cilindro a doppio effetto, senza cartiglio |
| `schemi-centralina.dxf` | una centralina oleodinamica: il serbatoio `0Z1` è disegnato tre volte |

I primi due vanno letti insieme:

- la bobina `-Y1` del foglio 2 è quella della valvola `1V1` del foglio 3;
- il contatto `-B1` del foglio 2 è quello del pressostato `0S1` del foglio 3.

Le cornici a tratto e punto (layer `TG_LOCATIONS`) dicono che cosa non sta nel quadro:
`+M1` a bordo macchina, `+P1` in pulsantiera.

## Errori messi apposta

| File | Dove | Errore |
|---|---|---|
| `schemi-elettrico.dxf` | foglio 2, contatto 23-24 di `-K1` | il rimando dice `/2.9`; la bobina è in `/2.1` |
| `schemi-elettrico.dxf` | foglio 2, sotto il morsetto `-X1:8` | il filo si ferma 0,5 mm sopra la linea dello `0V` |
| `schemi-elettrico.dxf` | foglio 2, fra `-X1:10` e `-K2:A1` | manca il numero del filo |
| `schemi-pneumatico.dxf` | foglio 3, manometro `0Z2` | il tubo passa di 0,3 mm oltre la linea: è un incrocio, non un collegamento |

Non sono errori:

- il filo del PE finisce sul cerchio del motore, perché il simbolo non ha un morsetto PE;
- `-K2` è sul confine fra le colonne 4 e 5.
