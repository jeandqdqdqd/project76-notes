---
type: "fonction IDA"
adresse: "0x141AEB2A0"
cheat_engine: "Project76Profile.exe+1AEB2A0"
categorie: "PNJ et IA"
reglages: 2
explique: "Non"
---
# sub\_141AEB2A0

- IDA : `0x141AEB2A0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+1AEB2A0`
- Catégorie supposée : PNJ et IA

## Réglages lus

- [[fCombatTargetProxyMinHeight]]
- [[fCombatTargetProxyMinRadius]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
v26 = fmaxf(*((float *)&v35 + 1) * 2.0, fCombatTargetProxyMinHeight);
v27 = fmaxf(fminf(*((float *)&v34 + 3), v35), fCombatTargetProxyMinRadius);
```

Valeurs des réglages dans l’exe :

- [[fCombatTargetProxyMinHeight]] = 32
- [[fCombatTargetProxyMinRadius]] = 16
