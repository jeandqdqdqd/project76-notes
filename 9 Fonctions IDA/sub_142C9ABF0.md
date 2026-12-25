---
type: "fonction IDA"
adresse: "0x142C9ABF0"
cheat_engine: "Project76Profile.exe+2C9ABF0"
categorie: "Combat"
reglages: 1
explique: "Non"
---
# sub\_142C9ABF0

- IDA : `0x142C9ABF0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2C9ABF0`
- Catégorie supposée : Combat

## Réglages lus

- [[fCombatPathingHeightOffsetMult]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
v6 = ((v6 * v6) + ((*(float *)a1 - *a2) * (*(float *)a1 - *a2))) + ((fCombatPathingHeightOffsetMult * v7) * (fCombatPathingHeightOffsetMult * v7));
```

Valeurs des réglages dans l’exe :

- [[fCombatPathingHeightOffsetMult]] = 3
