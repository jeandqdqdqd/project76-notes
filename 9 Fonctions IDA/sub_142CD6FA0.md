---
type: "fonction IDA"
adresse: "0x142CD6FA0"
cheat_engine: "Project76Profile.exe+2CD6FA0"
categorie: "PNJ et IA"
reglages: 2
explique: "Non"
---
# sub\_142CD6FA0

- IDA : `0x142CD6FA0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2CD6FA0`
- Catégorie supposée : PNJ et IA

## Réglages lus

- [[fCombatAvoidThreatCalculateThreatScoreTime]]
- [[fCombatAvoidThreatThreatScorePercentage]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
s012BFCF(qword_14853F088, (unsigned int)&v8, a2 + 16, a4, v5, 0, fCombatAvoidThreatCalculateThreatScoreTime);
return (fCombatAvoidThreatThreatScorePercentage * *(float *)(a1 + 8)) > v6;
```

Valeurs des réglages dans l’exe :

- [[fCombatAvoidThreatCalculateThreatScoreTime]] = 2
- [[fCombatAvoidThreatThreatScorePercentage]] = 0.5
