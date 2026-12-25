---
type: "fonction IDA"
adresse: "0x144EFF7C0"
cheat_engine: "Project76Profile.exe+4EFF7C0"
categorie: "Graphismes"
reglages: 2
explique: "Non"
---
# sub\_144EFF7C0

- IDA : `0x144EFF7C0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+4EFF7C0`
- Catégorie supposée : Graphismes

## Réglages lus

- `bEnableLuminanceHistogram:Display`
- [[uAverageLuminanceConfiguration|uAverageLuminanceConfiguration:Display]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( LowPart == v29 && v27 == v31 ) v22 = s4F02400(uAverageLuminanceConfiguration) + 5 * dword_149C5E5CC;
v54 = 5 * ((v52 - 1) & 1) + s4F02400(uAverageLuminanceConfiguration);
```

Valeurs des réglages dans l’exe :

- [[uAverageLuminanceConfiguration]] = 1
