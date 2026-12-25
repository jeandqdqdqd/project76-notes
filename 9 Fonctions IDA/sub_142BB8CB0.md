---
type: "fonction IDA"
adresse: "0x142BB8CB0"
cheat_engine: "Project76Profile.exe+2BB8CB0"
categorie: "PNJ et IA"
reglages: 3
explique: "Non"
---
# sub\_142BB8CB0

- IDA : `0x142BB8CB0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2BB8CB0`
- Catégorie supposée : PNJ et IA

## Réglages lus

- [[fCombatCoverCheckCoverAngleOffset]]
- [[fCombatCoverCheckCoverPartialNarrowCoverAngleOffset]]
- [[fCombatCoverLedgePartialCheckHeightMult]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
v12 = (*(_DWORD *)(a2 + 172) & 0x400) != 0 ? fCombatCoverCheckCoverPartialNarrowCoverAngleOffset : fCombatCoverCheckCoverAngleOffset;
if ( (*(_DWORD *)(a2 + 172) & 0x400) != 0 ) v15 = fCombatCoverLedgePartialCheckHeightMult;
```

Valeurs des réglages dans l’exe :

- [[fCombatCoverCheckCoverPartialNarrowCoverAngleOffset]] = -5
- [[fCombatCoverCheckCoverAngleOffset]] = -10
- [[fCombatCoverLedgePartialCheckHeightMult]] = 0.8
