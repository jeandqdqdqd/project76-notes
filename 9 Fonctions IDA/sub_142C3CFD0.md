---
type: "fonction IDA"
adresse: "0x142C3CFD0"
cheat_engine: "Project76Profile.exe+2C3CFD0"
categorie: "Combat"
reglages: 1
explique: "Non"
---
# sub\_142C3CFD0

- IDA : `0x142C3CFD0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2C3CFD0`
- Catégorie supposée : Combat

## Réglages lus

- [[fCombatMagicTacticalDuration]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
return (fCombatMagicTacticalDuration > *(float *)(a1 + 64)) + 4;
```

Valeurs des réglages dans l’exe :

- [[fCombatMagicTacticalDuration]] = 30
