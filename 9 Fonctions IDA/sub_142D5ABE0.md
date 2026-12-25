---
type: "fonction IDA"
adresse: "0x142D5ABE0"
cheat_engine: "Project76Profile.exe+2D5ABE0"
categorie: "Combat"
reglages: 2
explique: "Non"
---
# sub\_142D5ABE0

- IDA : `0x142D5ABE0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2D5ABE0`
- Catégorie supposée : Combat

## Réglages lus

- [[fCombatChargeAttackUpdateTime]]
- [[fCombatContinuousAttackUpdateTime]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
*(float *)(a1 + 20) = (fCombatContinuousAttackUpdateTime + dword_14892C73C) - v7;
*(float *)(a1 + 20) = (fCombatChargeAttackUpdateTime + dword_14892C73C) - *(float *)(a1 + 16);
```

Valeurs des réglages dans l’exe :

- [[fCombatContinuousAttackUpdateTime]] = 1
- [[fCombatChargeAttackUpdateTime]] = 0.1
