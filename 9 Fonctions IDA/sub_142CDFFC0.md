---
type: "fonction IDA"
adresse: "0x142CDFFC0"
cheat_engine: "Project76Profile.exe+2CDFFC0"
categorie: "PNJ et IA"
reglages: 2
explique: "Non"
---
# sub\_142CDFFC0

- IDA : `0x142CDFFC0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2CDFFC0`
- Catégorie supposée : PNJ et IA

## Réglages lus

- [[fCombatSurroundDistanceMax]]
- [[fCombatSurroundDistanceMin]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
v13 = (v39 + v12) + fCombatSurroundDistanceMin;
v14 = (v39 + v12) + fCombatSurroundDistanceMax;
```

Valeurs des réglages dans l’exe :

- [[fCombatSurroundDistanceMin]] = 128
- [[fCombatSurroundDistanceMax]] = 384
