---
type: "fonction IDA"
adresse: "0x142A2BFC0"
cheat_engine: "Project76Profile.exe+2A2BFC0"
categorie: "Autres"
reglages: 4
explique: "Non"
---
# sub\_142A2BFC0

- IDA : `0x142A2BFC0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2A2BFC0`
- Catégorie supposée : Autres

## Réglages lus

- `bSaveOnRest`
- `bSaveOnWait`
- `bStroud:Gameplay`
- [[iDifficulty|iDifficulty:GamePlay]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( iDifficulty >= 5 ) LABEL_17: result = (bStroud != 0) + 5;
if ( iDifficulty >= 5 ) LABEL_6: v3 = (bStroud != 0) + 5;
```

Valeurs des réglages dans l’exe :

- [[iDifficulty]] = 2
