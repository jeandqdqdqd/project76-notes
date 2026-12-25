---
type: "fonction IDA"
adresse: "0x140DBB2B0"
cheat_engine: "Project76Profile.exe+DBB2B0"
categorie: "Atelier et CAMP"
reglages: 1
explique: "Non"
---
# sub\_140DBB2B0

- IDA : `0x140DBB2B0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+DBB2B0`
- Catégorie supposée : Atelier et CAMP

## Réglages lus

- [[fMaxMsUsagePerFrame|fMaxMsUsagePerFrame:BudgetCaps]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
v2 = v2 / fMaxMsUsagePerFrame;
```

Valeurs des réglages dans l’exe :

- [[fMaxMsUsagePerFrame]] = 28
