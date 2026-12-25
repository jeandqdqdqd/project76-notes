---
type: "fonction IDA"
adresse: "0x142BBABB0"
cheat_engine: "Project76Profile.exe+2BBABB0"
categorie: "PNJ et IA"
reglages: 4
explique: "Non"
---
# sub\_142BBABB0

- IDA : `0x142BBABB0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2BBABB0`
- Catégorie supposée : PNJ et IA

## Réglages lus

- `fCombatCoverEnterDistance`
- [[fCombatCoverEnterSprintDistanceMax]]
- `fCombatCoverEnterSprintDistanceMin`
- `fCombatCoverEnterTweenTime`

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( a6 < 0.0 ) *(_DWORD *)(a1 + 60) = fCombatCoverEnterSprintDistanceMax;
```

Valeurs des réglages dans l’exe :

- [[fCombatCoverEnterSprintDistanceMax]] = 768
