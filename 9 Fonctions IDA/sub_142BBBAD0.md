---
type: "fonction IDA"
adresse: "0x142BBBAD0"
cheat_engine: "Project76Profile.exe+2BBBAD0"
categorie: "Combat"
reglages: 8
explique: "Non"
---
# sub\_142BBBAD0

- IDA : `0x142BBBAD0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2BBBAD0`
- Catégorie supposée : Combat

## Réglages lus

- [[fCombatMantleCollisionQueryDistance]]
- `fCombatMantleCollisionQueryForwardOffsetCover`
- `fCombatMantleCollisionQueryForwardOffsetCrouch`
- [[fCombatMantleCollisionQueryHeight]]
- `fCombatMantleCollisionQueryHorizontalOffsetCover`
- `fCombatMantleCollisionQueryHorizontalOffsetCrouch`
- `fCombatMantleCollisionQueryTestOffset`
- [[iCombatMantleCollisionQueryCount]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
v25 = iCombatMantleCollisionQueryCount + *(_DWORD *)(a1 + 40);
v33 = v29 - fCombatMantleCollisionQueryDistance;
```

Valeurs des réglages dans l’exe :

- [[iCombatMantleCollisionQueryCount]] = 6
- [[fCombatMantleCollisionQueryDistance]] = 64
