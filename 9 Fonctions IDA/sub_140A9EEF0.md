---
type: "fonction IDA"
adresse: "0x140A9EEF0"
cheat_engine: "Project76Profile.exe+A9EEF0"
categorie: "PNJ et IA"
reglages: 1
explique: "Non"
---
# sub\_140A9EEF0

- IDA : `0x140A9EEF0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+A9EEF0`
- Catégorie supposée : PNJ et IA

## Réglages lus

- [[fAIDistanceRadiusMinLocation]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
*((float *)v3 + 5) = fmaxf(*(float *)(v16 + 16), fAIDistanceRadiusMinLocation);
```

Valeurs des réglages dans l’exe :

- [[fAIDistanceRadiusMinLocation]] = 100
