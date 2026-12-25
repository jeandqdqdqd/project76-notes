---
type: "fonction IDA"
adresse: "0x144BBCD00"
cheat_engine: "Project76Profile.exe+4BBCD00"
categorie: "Autres"
reglages: 1
explique: "Non"
---
# sub\_144BBCD00

- IDA : `0x144BBCD00` (touche **G**)
- Cheat Engine : `Project76Profile.exe+4BBCD00`
- Catégorie supposée : Autres

## Réglages lus

- [[fPseudoSweptSegmentMinObstacleWidth|fPseudoSweptSegmentMinObstacleWidth:BSPathing]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
v13.m128_f32[0] = v8.m128_f32[0] / fPseudoSweptSegmentMinObstacleWidth;
v14 = (v8.m128_f32[0] / fPseudoSweptSegmentMinObstacleWidth);
```

Valeurs des réglages dans l’exe :

- [[fPseudoSweptSegmentMinObstacleWidth]] = 30
