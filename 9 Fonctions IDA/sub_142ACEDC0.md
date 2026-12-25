---
type: "fonction IDA"
adresse: "0x142ACEDC0"
cheat_engine: "Project76Profile.exe+2ACEDC0"
categorie: "Déplacement des PNJ"
reglages: 1
explique: "Non"
---
# sub\_142ACEDC0

- IDA : `0x142ACEDC0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2ACEDC0`
- Catégorie supposée : Déplacement des PNJ

## Réglages lus

- [[fMinStairSpeed|fMinStairSpeed:Pathfinding]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( v11 >= 5.0 && v11 < fMinStairSpeed ) *(_DWORD *)(v9 + 160) = fMinStairSpeed;
```

Valeurs des réglages dans l’exe :

- [[fMinStairSpeed]] = 80
