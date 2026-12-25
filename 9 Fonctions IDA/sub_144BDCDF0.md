---
type: "fonction IDA"
adresse: "0x144BDCDF0"
cheat_engine: "Project76Profile.exe+4BDCDF0"
categorie: "Déplacement des PNJ"
reglages: 2
explique: "Non"
---
# sub\_144BDCDF0

- IDA : `0x144BDCDF0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+4BDCDF0`
- Catégorie supposée : Déplacement des PNJ

## Réglages lus

- [[uAttachFailureForceAttachThreshold|uAttachFailureForceAttachThreshold:Pathfinding]]
- [[uAttachFailureLogLimiter|uAttachFailureLogLimiter:Pathfinding]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( uAttachFailureLogLimiter != 0 && *(_DWORD *)(*a3 + 104) % uAttachFailureLogLimiter == 0 && s00AE01B(qword_149C12950, 3) != 0 ) {
if ( uAttachFailureForceAttachThreshold != 0 && *(_DWORD *)(*a3 + 104) >= uAttachFailureForceAttachThreshold ) s4BDDF50(*a1, a3);
```

Valeurs des réglages dans l’exe :

- [[uAttachFailureLogLimiter]] = 100
- [[uAttachFailureForceAttachThreshold]] = 500
