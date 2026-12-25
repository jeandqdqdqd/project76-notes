---
type: "fonction IDA"
adresse: "0x142DDDE90"
cheat_engine: "Project76Profile.exe+2DDDE90"
categorie: "Armes"
reglages: 2
explique: "Non"
---
# sub\_142DDDE90

- IDA : `0x142DDDE90` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2DDDE90`
- Catégorie supposée : Armes

## Réglages lus

- `fCombatCoverSuppressiveFireSuppressorWaitTimeMax`
- [[fCombatCoverSuppressiveFireSuppressorWaitTimeMin]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( (*(_DWORD *)(v8 + 48) & 4) != 0 ) v9 = fCombatCoverSuppressiveFireSuppressorWaitTimeMin;
```

Valeurs des réglages dans l’exe :

- [[fCombatCoverSuppressiveFireSuppressorWaitTimeMin]] = 0.5
