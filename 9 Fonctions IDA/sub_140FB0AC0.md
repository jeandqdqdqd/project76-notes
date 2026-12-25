---
type: "fonction IDA"
adresse: "0x140FB0AC0"
cheat_engine: "Project76Profile.exe+FB0AC0"
categorie: "Monde et météo"
reglages: 12
explique: "Non"
---
# sub\_140FB0AC0

- IDA : `0x140FB0AC0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+FB0AC0`
- Catégorie supposée : Monde et météo

## Réglages lus

- [[fBSUnitsPerFoot]]
- `fLandBorderHeightFt:Landscape`
- `fQuadBorderHeightFt:Landscape`
- [[iLandBorder1B|iLandBorder1B:Landscape]]
- [[iLandBorder1G|iLandBorder1G:Landscape]]
- `iLandBorder1R:Landscape`
- [[iLandBorder2B|iLandBorder2B:Landscape]]
- [[iLandBorder2G|iLandBorder2G:Landscape]]
- `iLandBorder2R:Landscape`
- [[iQuadBorderB|iQuadBorderB:Landscape]]
- [[iQuadBorderG|iQuadBorderG:Landscape]]
- `iQuadBorderR:Landscape`

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
*((float *)&v116 + 1) = iLandBorder1G * 0.003921569;
*((float *)&v116 + 2) = iLandBorder1B * 0.003921569;
*((float *)&v117 + 1) = iLandBorder2G * 0.003921569;
*((float *)&v117 + 2) = iLandBorder2B * 0.003921569;
*((float *)&v115 + 1) = iQuadBorderG * 0.003921569;
*((float *)&v115 + 2) = iQuadBorderB * 0.003921569;
```

Valeurs des réglages dans l’exe :

- [[iLandBorder1G]] = 255
- [[iLandBorder1B]] = 0
- [[iLandBorder2G]] = 0
- [[iLandBorder2B]] = 0
- [[iQuadBorderG]] = 255
- [[iQuadBorderB]] = 255
