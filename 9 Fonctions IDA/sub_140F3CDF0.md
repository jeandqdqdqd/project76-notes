---
type: "fonction IDA"
adresse: "0x140F3CDF0"
cheat_engine: "Project76Profile.exe+F3CDF0"
categorie: "Déplacement des PNJ"
reglages: 1
explique: "Non"
---
# sub\_140F3CDF0

- IDA : `0x140F3CDF0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+F3CDF0`
- Catégorie supposée : Déplacement des PNJ

## Réglages lus

- [[fTweenerAnimDurationOffset|fTweenerAnimDurationOffset:Pathfinding]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( s00991B6(v8, a4, a5, a5 + 16, a5 + 160, a5 + 32, a5 + 48, a5 + 64, a5 + 80) == 0 || s0F3CFF0(a4, a5 + 16, v9, a5 + 96) == 0 || a6 != 0 && fTweenerAnimDurationOffset >= *(float *)(a5 + 160) ) {
```

Valeurs des réglages dans l’exe :

- [[fTweenerAnimDurationOffset]] = 0.1
