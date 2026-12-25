---
type: "fonction IDA"
adresse: "0x144ACC3F0"
cheat_engine: "Project76Profile.exe+4ACC3F0"
categorie: "Technique et tests"
reglages: 1
explique: "Non"
---
# sub\_144ACC3F0

- IDA : `0x144ACC3F0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+4ACC3F0`
- Catégorie supposée : Technique et tests

## Réglages lus

- [[fBendableSplineSagPct|fBendableSplineSagPct:General]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
v7 = (fsqrt(v4) * fBendableSplineSagPct) * a1[9];
```

Valeurs des réglages dans l’exe :

- [[fBendableSplineSagPct]] = 1.4
