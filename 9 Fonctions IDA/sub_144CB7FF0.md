---
type: "fonction IDA"
adresse: "0x144CB7FF0"
cheat_engine: "Project76Profile.exe+4CB7FF0"
categorie: "Déplacement des PNJ"
reglages: 1
explique: "Non"
---
# sub\_144CB7FF0

- IDA : `0x144CB7FF0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+4CB7FF0`
- Catégorie supposée : Déplacement des PNJ

## Réglages lus

- [[fMaxDistanceFromNavmeshMult|fMaxDistanceFromNavmeshMult:Pathfinding]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
*(float *)(a1 + 60) = fMaxDistanceFromNavmeshMult * a9;
```

Valeurs des réglages dans l’exe :

- [[fMaxDistanceFromNavmeshMult]] = 0.25
