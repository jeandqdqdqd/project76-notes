---
type: "fonction IDA"
adresse: "0x142DCD0F0"
cheat_engine: "Project76Profile.exe+2DCD0F0"
categorie: "PNJ et IA"
reglages: 1
explique: "Non"
---
# sub\_142DCD0F0

- IDA : `0x142DCD0F0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2DCD0F0`
- Catégorie supposée : PNJ et IA

## Réglages lus

- [[fCombatCoverBlindFireSuppressUpdateTime]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
a1[4] = (fCombatCoverBlindFireSuppressUpdateTime + dword_14892C73C) - a1[3];
```

Valeurs des réglages dans l’exe :

- [[fCombatCoverBlindFireSuppressUpdateTime]] = 0.25
