---
type: "fonction IDA"
adresse: "0x142C4FBD0"
cheat_engine: "Project76Profile.exe+2C4FBD0"
categorie: "Combat"
reglages: 1
explique: "Non"
---
# sub\_142C4FBD0

- IDA : `0x142C4FBD0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2C4FBD0`
- Catégorie supposée : Combat

## Réglages lus

- [[fCombatMagicTacticalDuration]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( *(_DWORD *)(*(_QWORD *)(*(_QWORD *)(a1 + 56) + 408LL) + 248LL) == 47 ) v1 = fCombatMagicTacticalDuration > 3.4028235e38;
else v1 = *(float *)(a1 + 64) < fCombatMagicTacticalDuration;
```

Valeurs des réglages dans l’exe :

- [[fCombatMagicTacticalDuration]] = 30
