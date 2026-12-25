---
type: "fonction IDA"
adresse: "0x142BA2BE0"
cheat_engine: "Project76Profile.exe+2BA2BE0"
categorie: "Combat"
reglages: 3
explique: "Non"
---
# sub\_142BA2BE0

- IDA : `0x142BA2BE0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2BA2BE0`
- Catégorie supposée : Combat

## Réglages lus

- `fCombatAreaHoldPositionDisgengageDistance`
- [[fCombatAreaHoldPositionDisgengageTime]]
- `fCombatAreaHoldPositionUpdateTime`

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( v14 != 0 && (dword_14892C73C - *(float *)(v14 + 180)) >= fCombatAreaHoldPositionDisgengageTime && (dword_14892C73C - *(float *)(v14 + 188)) >= fCombatAreaHoldPositionDisgengageTime && s0062BB6(*(_QWORD *)(*(_QWORD *)(a1 + 16) + 72LL), v2) == 0 ) {
```

Valeurs des réglages dans l’exe :

- [[fCombatAreaHoldPositionDisgengageTime]] = 15
