---
type: "fonction IDA"
adresse: "0x144EAADA0"
cheat_engine: "Project76Profile.exe+4EAADA0"
categorie: "Graphismes"
reglages: 3
explique: "Non"
---
# sub\_144EAADA0

- IDA : `0x144EAADA0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+4EAADA0`
- Catégorie supposée : Graphismes

## Réglages lus

- [[fSMObjRejectionSize|fSMObjRejectionSize:Display]]
- [[fSMProjRadiusRejectionSize|fSMProjRadiusRejectionSize:Display]]
- [[uSMObjRejectionSplit|uSMObjRejectionSplit:Display]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
result = s4EA8B10( *(_DWORD *)(v6 + 16), v32, v30, (unsigned int)&v41, uSMObjRejectionSplit, fSMObjRejectionSize, fSMProjRadiusRejectionSize);
```

Valeurs des réglages dans l’exe :

- [[uSMObjRejectionSplit]] = 2
- [[fSMObjRejectionSize]] = 250
- [[fSMProjRadiusRejectionSize]] = 0.02
