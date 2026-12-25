---
type: "fonction IDA"
adresse: "0x140F3CCB0"
cheat_engine: "Project76Profile.exe+F3CCB0"
categorie: "Déplacement des PNJ"
reglages: 1
explique: "Non"
---
# sub\_140F3CCB0

- IDA : `0x140F3CCB0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+F3CCB0`
- Catégorie supposée : Déplacement des PNJ

## Réglages lus

- [[fTweenerAnimDurationOffset|fTweenerAnimDurationOffset:Pathfinding]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( s00991B6(v12, a2, a3, a3 + 16, v5, v11, v10, v9, v7) == 0 || s0F3CFF0(a2, a3 + 16, v13, a3 + 96) == 0 || a4 != 0 && fTweenerAnimDurationOffset >= *v5 ) {
```

Valeurs des réglages dans l’exe :

- [[fTweenerAnimDurationOffset]] = 0.1
