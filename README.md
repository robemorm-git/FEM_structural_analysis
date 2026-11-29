# Supporto per laptop curvo – Progettazione CAD e analisi FEM

Progetto personale: progettazione di un supporto curvo per laptop in AutoCAD,
verifica strutturale con il metodo degli elementi finiti in COMSOL Multiphysics
e preparazione del modello per la stampa 3D.

![Tensione di von Mises – vista isometrica](media/von_mises_iso.png)

## Modello CAD

Il supporto è formato da una base ad arco e da due bracci inclinati su cui appoggia il laptop.

**Visualizza il modello in 3D direttamente su GitHub:** [curvato-stand.stl](cad/curvato-stand.stl)

## Analisi FEM (COMSOL Multiphysics)

| Parametro | Valore |
|---|---|
| Tipo di studio | Meccanica strutturale, statico lineare |
| Materiale | PETG (snervamento ≈ 50 MPa) |
| Carico | 30 N (≈ 3 kg) |
| Vincoli | Base incastrata (fixed constraint) |
| Mesh | Tetraedrica |

### Risultati

| Vista laterale | Vista dall'alto |
|---|---|
| ![Vista laterale](media/von_mises_side.png) | ![Vista dall'alto](media/von_mises_top.png) |

- **Tensione di von Mises massima:** circa 12 MPa, concentrata alle estremità dei bracci, vicino ai punti di vincolo e di applicazione del carico.
- Nella maggior parte della struttura la tensione resta sotto i 2–3 MPa.
- **Coefficiente di sicurezza:** circa 4 rispetto allo snervamento del PETG (≈ 50 MPa / 12 MPa). Le parti stampate in 3D hanno proprietà ridotte tra un layer e l'altro, quindi il margine effettivo è più basso ma resta adeguato.

Il report completo è in [report/stress_deformation_analysis.pdf](report/stress_deformation_analysis.pdf).

## Struttura della repository

```
cad/      modello per la stampa 3D (.stl)
comsol/   modello COMSOL (.mph)
media/    immagini dei risultati
report/   report dell'analisi (PDF)
```

## Strumenti

AutoCAD · COMSOL Multiphysics · Stampa 3D (FDM)
